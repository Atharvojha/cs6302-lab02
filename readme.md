# CS6302 — Lab Activity 2: Time-Travel Metrics for a Food-Delivery Application

**Roll number:** 2026204021
**Repository:** `https://github.com/Atharvojha/cs6302-lab02`

| Deliverable | File |
|---|---|
| All `CREATE TABLE` / `CREATE PROCEDURE` statements | [`solution.sql`](solution.sql) |
| Assumptions, KPI rationale, cursor discussion | `readme.md` (this file) |

Everything below was developed and verified against **MySQL 9.7.1** on the full
dataset (829,801 event rows / 100,000 orders).

---

## 1. How to run

```bash
unzip delivery_data_100k_expanded_pins.csv.zip
```

Edit the path in the `LOAD DATA LOCAL INFILE` statement near the top of
`solution.sql` so it points at the unzipped CSV, then:

```bash
mysql -u root -p --local-infile=1 < solution.sql
```

`--local-infile=1` is needed on the client, and the server needs
`local_infile=ON` (`SET GLOBAL local_infile = 1;`). The script ends by calling
both procedures, so after it finishes both target tables are populated.

The script creates and uses the database **`fooddelivery_2026204021`** (roll
number appended, per instruction). Re-running the whole file is safe: it uses
`CREATE DATABASE IF NOT EXISTS` plus `DROP TABLE IF EXISTS` / `DROP PROCEDURE IF
EXISTS`, so it never drops the database itself.

Objects created:

| Object | Type | Purpose |
|---|---|---|
| `eventlog_staging` | table | raw CSV landing zone |
| `deliverystatistics` | table | Task 1 target |
| `requestorstatistics` | table | Task 3 target |
| `PopulateDeliveryStatistics()` | procedure | Task 2 |
| `PopulateRequestorStatistics()` | procedure | Task 3 |

Observed runtimes on my laptop (Apple silicon, default InnoDB config):
load ≈ 8 s, `PopulateDeliveryStatistics()` ≈ 12 s,
`PopulateRequestorStatistics()` ≈ 8 s.

---

## 2. What the data actually looks like

I profiled the CSV before writing any SQL; these facts drove the assumptions
below.

| Fact | Value |
|---|---|
| Event rows / distinct orders | 829,801 / 100,000 |
| Distinct requestors / partners / PINs | 2,000 / 300 / 18 |
| Date range | 2026-01 … 2026-12 (single year) |
| `PendingAssignment` events | 109,921 → **9,921 orders were re-assigned** |
| Max `PendingAssignment` per order | 2 (so at most one re-assignment) |
| `Dropped` events | 9,921 — exactly one per re-assignment |
| Rows with empty `PartnerID` and status ≠ `PendingAssignment` | 0 |
| Orders with more than one `PINCode` | 0 |
| Orders with more than one `OrderRequestorID` | 0 |
| `PendingAssignment` count vs `Accepted` count | equal (109,921) |

A representative dropped-and-reassigned order (`ORD-8`) — this is the shape the
whole design has to handle:

```
        PendingAssignment  02:17:09     (PartnerID = '')
PRT-189 Accepted           02:21:09
PRT-189 HeadingforPickup   02:22:09
PRT-189 Dropped            02:27:09     <- attempt 1 ends here
        PendingAssignment  02:27:34     (PartnerID = '')
PRT-129 Accepted           02:28:34
PRT-129 ... PickedUp ... ArrivedatDoorStep ...
PRT-129 Delivered          02:57:34
```

---

## 3. Assumptions

Every assumption is applied consistently across both procedures.

**A1 — Database name.** All work lives in `fooddelivery_2026204021`; the roll
number is appended to the database name as instructed.

**A2 — Staging is a faithful copy.** `eventlog_staging` mirrors the six CSV
columns with no cleaning or de-duplication. The only added column is `EventID`,
an `AUTO_INCREMENT` surrogate key. Because `LOAD DATA` inserts in file order,
`EventID` also preserves the original row order.

**A3 — Timestamps are naive local datetimes.** Stored as `DATETIME`, no
timezone conversion. The whole dataset falls in calendar year 2026, so
`YearofOrder` is always 2026 — the column is kept anyway so the schema still
works for multi-year data.

**A4 — Event ordering within an order is `(Timestamp, EventID)`.** The
timestamp is the primary sort key; `EventID` breaks ties deterministically if
two events of the same order share a timestamp. Without a tie-breaker the
sequence-dependent metrics would be non-deterministic.

**A5 — Attribution rule for dropped-and-reassigned orders (the key decision).**
I attribute per **assignment attempt**, not per order.

> An *assignment attempt* is one `PendingAssignment` event together with every
> subsequent event of that order up to (but not including) the next
> `PendingAssignment`. Every event in an attempt is attributed to the partner
> named on that attempt's `Accepted` event.

So for `ORD-8` above, attempt 1 (including its `Dropped`) is charged to
PRT-189, and attempt 2 (including the `Delivered`) is charged to PRT-129.

*Why not "original partner" or "final partner"?* Both alternatives break the
`TotalDropped` column. Under **final-partner** attribution the `Dropped` event
would be charged to PRT-129, who did not drop anything — a partner scorecard
that blames the rescuer is useless. Under **original-partner** attribution the
successful delivery would be credited to PRT-189, who never picked the order
up. Attempt-level attribution is the only rule where every one of the 14 status
counts lands on the partner who actually generated that event, and it is the
rule an operations team would want when ranking partners. Its cost is that a
re-assigned order appears in two partner buckets, which is called out in A12.

**A6 — PINCode is an order-level attribute.** Verified constant within every
order (0 violations), so `MIN(PINCode)` per order is used and both attempts of a
re-assigned order share the same PIN bucket.

**A7 — Placement month/year always come from the order's *first*
`PendingAssignment`.** This is what the brief specifies, and I apply it to
*all* events of the order, including a second attempt. So if an order is placed
at 23:58 on 31 March and re-assigned at 00:03 on 1 April, both attempts are
reported under March 2026. This keeps one order in one calendar period.

**A8 — Empty `PartnerID` is back-filled, not treated as a partner.**
`PartnerID` is `''` (not NULL) on `PendingAssignment` rows; the staging column
is therefore `NOT NULL DEFAULT ''`. Those rows are attributed to the partner who
accepted that attempt (A5), so `TotalPendingAssignment` is charged to the
accepting partner rather than to a junk `''` bucket. In this dataset every
attempt has an `Accepted` event, so no `''` bucket is produced (verified: 0
rows). Defensively, if an attempt ever had no `Accepted`, its events would
collect under `PartnerID = ''`.

**A9 — Time differences are whole minutes.** `TIMESTAMPDIFF(MINUTE, …)` as the
brief requires, which **truncates** rather than rounds (a 4 min 25 s gap counts
as 4). The per-order values are integers; only the bucket *average* is stored
as `DECIMAL(10,2)`.

**A10 — Scope of each time metric.** Three of the four are measured *within one
attempt*; `TimetoDeliver` is measured *across the whole order*:

| Metric | Measured from → to | Scope |
|---|---|---|
| `TimetoAccept` | that attempt's `PendingAssignment` → its `Accepted` | attempt |
| `TimetoPickup` | that attempt's `Accepted` → its `PickedUp` | attempt |
| `TimetoArriveatDoorStep` | that attempt's `PickedUp` → its `ArrivedatDoorStep` | attempt |
| `TimetoDeliver` | the **order's first** `PendingAssignment` → `Delivered` | order |

`TimetoDeliver` is defined by the brief as running from the *first*
`PendingAssignment`, so for a re-assigned order it deliberately includes the
time wasted on the failed first attempt, and that whole span is charged to the
partner who finally delivered. This is asymmetric with the other three metrics
and slightly unfair to the rescuing partner, but it is what the specification
asks for, so I implemented it literally rather than "fixing" it. It is also the
right number from the *customer's* point of view, which is why the same
definition is reused for `AvgTimeToDeliver` in `requestorstatistics`.

**A11 — Averages ignore missing milestones.** `AVG()` skips NULLs, so
`TimetoPickup` averages only over attempts that actually reached `PickedUp`. An
attempt that was dropped or cancelled early contributes to the counts but not
to the later time metrics, and a bucket where *no* attempt reached a milestone
stores `NULL` there rather than 0 — 0 would wrongly read as "instant".

**A12 — `TotalOrders` is `COUNT(DISTINCT OrderID)`,** exactly as defined in the
brief. Consequence worth stating: because a re-assigned order is attributed to
two partners (A5), summing `TotalOrders` over all buckets gives **109,892**, not
100,000. That is 109,921 attempts minus **29** orders that were re-offered to
the *same* partner twice and so are correctly counted once in that partner's
bucket (verified). `TotalOrders` is a per-bucket count, not a global order
count, and must not be summed across partners.

**A13 — `requestorstatistics` grain is (requestor, year, month).** One row per
requestor per calendar month, matching `deliverystatistics`'s monthly period so
the two tables can be joined on the same period. This gives 23,633 rows. A
lifetime-per-requestor grain would have been simpler but would hide month-over-
month trends, which is what an ops team actually watches.

**A14 — An order's outcome is the presence of the corresponding event.** An
order counts as delivered / cancelled / failed / returned if it contains at
least one `Delivered` / `Cancelled` / `DeliveryFailed` / `Returned` event. These
outcomes are mutually exclusive in this dataset, so
`FulfilmentRate + CancellationRate + FailureRate ≈ 100`, but nothing in the
schema enforces that.

**A15 — Rates are percentages over `TotalOrdersPlaced`,** stored as
`DECIMAL(5,2)`. The denominator is orders placed in that requestor-month, so
rates are directly comparable across requestors of different sizes.

**A16 — "Most used" / "most frequent" ties are broken deterministically** by
the smaller `PINCode` / `PartnerID` (`ROW_NUMBER() … ORDER BY COUNT(*) DESC,
<id>`). Without the second sort key the winner would be arbitrary and the
procedure would not be reproducible. `MostFrequentPartnerID` counts *distinct
orders accepted*, not raw events, so a partner is not inflated by orders that
happen to emit more status rows.

**A17 — Both procedures are re-runnable via `TRUNCATE`.** Each begins by
truncating its target table and dropping its temporary tables, then rebuilds
from scratch. I chose truncate-and-rebuild over an upsert because the metrics
are full-history aggregates — an upsert would leave behind stale buckets whose
source rows had been deleted. Verified idempotent: a second consecutive run
produces a byte-identical result (0 rows added, 0 rows lost, both tables).

---

## 4. Task 2 — how `PopulateDeliveryStatistics()` works

Five steps, mixing cursor and set-based work as the brief allows:

| Step | Technique | Does |
|---|---|---|
| 1 | `GROUP BY` | one row per order → PIN + placement month/year (A7) |
| 2 | **explicit cursor** | splits orders into attempts, computes the 4 time metrics |
| 3 | window function | attempt number for all 829,801 event rows |
| 4 | `GROUP BY` | the 14 status counts |
| 5 | `UPDATE … JOIN` | writes the 4 averages onto the target rows |

**The cursor (step 2)** satisfies the required elements: `DECLARE cur_events
CURSOR FOR …`, `DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = 1`, and a
`LOOP … FETCH … LEAVE` block. It walks the event log once in
`(OrderID, Timestamp, EventID)` order carrying running state — the order's
first `PendingAssignment`, the current attempt's `PendingAssignment`, and the
`Accepted` / `PickedUp` timestamps. A `PendingAssignment` row closes the
previous attempt (writing one row into a temp table) and opens a new one; the
final attempt is flushed when the handler fires. Two efficiency choices:

- the cursor selects **only the five milestone statuses** it needs
  (494,587 of 829,801 rows), since the other statuses do not bound any metric;
- it writes **one row per attempt** (~110k inserts) instead of one statement
  per event, which is what keeps the pass at ~12 s instead of minutes.

Step 3 numbers every event's attempt with a running count of
`PendingAssignment` rows:

```sql
SUM(CASE WHEN Status = 'PendingAssignment' THEN 1 ELSE 0 END)
    OVER (PARTITION BY OrderID ORDER BY `Timestamp`, EventID
          ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

Joining that to the cursor's attempt table on `(OrderID, AttemptNo)` gives every
event its owning partner, and the counts then fall out of a single `GROUP BY`.

---

## 5. Task 3 — `requestorstatistics` KPI rationale

The delivery table answers *"which partner/area is underperforming?"*. This one
answers the mirror question: *"which customer is having a bad experience, and
is it bad enough that we are about to lose them?"* Every KPI is picked to be
something an ops team can act on.

| KPI | Why an ops team needs it |
|---|---|
| `TotalOrdersPlaced` | Demand and customer value. Also the denominator for every rate, and the thing that tells you whether a bad rate is a real signal or just two orders. |
| `TotalDelivered` | The count of times the platform actually did its job for this customer. |
| `TotalCancelled` | Absolute cancellation volume — feeds refund/credit workload, which a rate alone hides. |
| `TotalDeliveryFailed` | Failures are worse than cancellations: the food was made, picked up, and then lost. Directly a cost line. |
| `TotalReturned` | Confirms the failed order physically came back to the store, so failure cost can be reconciled against returned stock. |
| `TotalReassigned` | Orders that needed a second partner. A customer silently absorbing repeated re-assignments is a churn risk long before they complain. |
| `CancellationRate` | Normalised, so a 20-order and a 2-order customer are comparable. A persistently high rate usually means a bad address or an unservable area, not a bad customer. |
| `FailureRate` | The single best "is this customer being failed by us?" number; the natural trigger for proactive credits. |
| `FulfilmentRate` | The positive framing, and the one to put on a dashboard — it is what the customer perceives as reliability. |
| `ReassignmentRate` | Separates *area* problems (many partners dropping the same PIN) from *partner* problems. |
| `AvgTimeToAccept` | Time the customer spends staring at "finding a partner". Long values point at supply shortage in the customer's PIN at their usual order time. |
| `AvgTimeToDeliver` | The headline promise. Compared against the SLA to decide whether this customer is being systematically under-served. |
| `WorstTimeToDeliver` | Averages hide disasters. One 95-minute delivery drives a complaint far more than a slightly high mean, so the max is tracked separately. |
| `DistinctPINsUsed` / `MostUsedPIN` | Where this customer actually orders. `MostUsedPIN` lets a bad customer experience be traced to a bad *area*, and links this table straight back to `deliverystatistics`. |
| `DistinctPartnersUsed` / `MostFrequentPartnerID` | Detects concentration. If one customer's failures all trace to one partner, that is a partner problem; if they are spread over 14 partners, it is an area or address problem. |
| `FirstOrderTimestamp` / `LastOrderTimestamp` | Activity window within the month — cheap recency/engagement signal and a lapsed-customer flag. |

`PopulateRequestorStatistics()` is written **entirely set-based** (window
functions, no cursor) on purpose, so the two procedures form a direct
comparison — see the next section.

---

## 6. Task 4 — cursor vs. set-based

**Metric chosen: `TimetoAccept`.**

Yes, it can be done set-based, and I implemented it both ways to be sure:
`MAX(CASE WHEN Status = 'PendingAssignment' THEN Timestamp END) OVER (PARTITION
BY OrderID ORDER BY Timestamp, EventID ROWS UNBOUNDED PRECEDING)` carries the
current attempt's assignment timestamp down to each `Accepted` row, so a single
`TIMESTAMPDIFF` on the filtered result reproduces exactly what the cursor
computes row by row (`PopulateRequestorStatistics()` step 2 does this, and it
agrees with the cursor's numbers). What is gained by going set-based is speed
and simplicity: the optimizer sorts each `OrderID` partition once and streams
the frame in C, whereas the cursor pays interpreter overhead for all 494,587
fetches plus ~110k single-row inserts. Measured on the full dataset the cursor
pass takes ~12 s against ~2.8 s for the equivalent window query — and both
return the same 109,921 pairs with the same 3.00-minute mean, so the speedup
costs nothing in accuracy. The gap widens with data volume, because the
procedural version cannot be parallelised or spilled efficiently. What is lost is shared state: the cursor
computes **all four** time metrics in one pass because `first_pa`, `pa_ts`,
`acc_ts` and `pick_ts` are all live in the same iteration, while the set-based
version needs a separate window expression (and effectively a separate sort) per
metric, and the "an attempt ends at the next `PendingAssignment`" rule has to be
re-expressed in every one of them. So the honest trade-off is that set-based
wins decisively for any *single* metric, while the cursor stays defensible when
one ordered walk has to maintain a genuine multi-variable state machine — which
is exactly why I used the cursor in Task 2 and window functions in Task 3.

---

## 7. Verification

Checks run against the **full** dataset after both procedures completed.

| Check | Result |
|---|---|
| Rows loaded / distinct orders | 829,801 / 100,000 — matches the brief |
| All 14 status counts, `deliverystatistics` vs raw event log | identical on every status |
| Sum of all 14 count columns vs `COUNT(*)` on staging | 829,801 = 829,801 — no event lost or double-counted |
| Buckets with `PartnerID = ''` | 0 (A8) |
| `requestorstatistics` totals vs raw log | 100,000 placed / 89,882 delivered / 5,019 cancelled / 5,099 failed / 9,921 reassigned — all match |
| `MostUsedPIN` / `MostFrequentPartnerID` NULLs | 0 |
| Cursor vs. set-based `TimetoAccept` | both produce 109,921 pairs, mean 2.9962 min — the two implementations agree |
| Idempotency (2nd consecutive run) | 0 rows added, 0 rows lost, both tables |

Hand-checked `ORD-8` (the reassigned order shown in §2) against the CSV:

| Attempt | Attributed partner | TimetoAccept | TimetoPickup | TimetoArriveatDoorStep | TimetoDeliver |
|---|---|---|---|---|---|
| 1 (dropped) | PRT-189 | 4 | NULL | NULL | NULL |
| 2 (delivered) | PRT-129 | 1 | 16 | 11 | 40 |

These are the per-attempt values the cursor produces; the `(452001, PRT-189,
6, 2026)` and `(452001, PRT-129, 6, 2026)` buckets they feed into also contain
other orders, so the bucket averages in `deliverystatistics` are not these
numbers. Both attempts match manual calculation from the raw timestamps:
PRT-189 keeps its
own 4-minute accept and its drop, PRT-129 keeps the delivery, and PRT-129's
`TimetoDeliver` of 40 minutes is measured from the order's *first*
`PendingAssignment` at 02:17:09 (A10), not from its own acceptance.

Resulting metric ranges across all 52,976 buckets look operationally plausible:

| Metric | Min | Avg | Max |
|---|---|---|---|
| `TimetoAccept` | 1.00 | 3.00 | 5.00 |
| `TimetoPickup` | 8.00 | 21.22 | 73.00 |
| `TimetoArriveatDoorStep` | — | 20.97 | — |
| `TimetoDeliver` | 22.00 | 48.36 | 104.00 |

---

## 8. Known limitations

- `TIMESTAMPDIFF(MINUTE, …)` truncates, so every duration is biased low by up
  to 59 seconds (A9). Seconds-level precision would need
  `TIMESTAMPDIFF(SECOND, …)/60`; I kept minutes because the brief asked for
  minute-based differences.
- `TimetoDeliver` charges a re-assigned order's wasted first-attempt time to
  the rescuing partner (A10). Documented rather than silently changed, because
  the brief defines the metric from the first `PendingAssignment`.
- The cursor is the slowest step by a wide margin; §6 explains why it is kept.
- `DistinctPartnersUsed` counts partners that *accepted* an order, so a
  requestor whose order was only ever pending contributes 0. Not reachable in
  this dataset (every attempt has an `Accepted`).
- The dataset spans one year only, so `YearofOrder` is untested against
  multi-year data, and month-over-month comparisons never cross a year boundary.
