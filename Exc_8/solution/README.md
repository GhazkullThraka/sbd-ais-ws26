# Exercise 8

### Which team is not served, and why?  
The ops_view team is not served. In the starter query withWatermark("event_time", "5 seconds") and mode="append", Spark closes each 10-second interval about 7 seconds after it ends (5 s watermark + ~2 s processing) and discards its state. This serves the on-call engineer (p95 <= 20 s), but because 5% of phone logs arrive up to 30 seconds late, Spark drops all records arriving more than 5 seconds behind the watermark, leaving the operations report below its 
accuracy requirement.

### 1. Decision

Which architecture, and why?  
I chose Architecture B. In update mode, Spark sends an alert in the very first micro-batch where a user crosses 2 severe crashes in a 10-second interval, without waiting for the watermark. At the same time, the 35-second watermark keeps window state open long enough for logs arriving up to 30 seconds late to update counts and emit revised rows. Architecture A fails the on-call latency target (> 30 s delay), and Architecture C requires maintaining two separate pipelines.

What does it cost: which team waits?  
Nobody waits for the initial alert, while the operations team must wait until the 35-second watermark passes before treating an interval's crash count as final.

What must every reader of crash_alerts do?  
Because crash_alerts becomes an upsert stream rather than an append-only stream of unique events, every reader must key messages by interval, user_id and handle both updates and repeats.

Can the alerts and the report disagree?  
Temporarily, yes, while late records are still arriving (pager keeps the first count it saw, while ops_view overwrites with newer counts). However, because both teams read from the same crash_alerts topic rather than separate batch and stream pipelines, they never permanently diverge and ops_view converges to the exact final count once the watermark passes.

### 2. Query in Spark

![1](ui-runs.png)
![1](ui-delay.png)
![1](ui-state.png)

Spark reads new Kafka offsets in continuous micro-batches (1.5–2.5s), maintains per-user, 10-second-interval crash counts in its state store across batches, tracks max(event_time) - 35 seconds via the watermark to know when old intervals can be evicted, and persists both committed Kafka offsets and state-store snapshots to CHECKPOINT after each micro-batch finishes writing.

Why is your alert delay what it is?  
Micro-batches complete in 1.5–2.5s (peaking at ~2.8 s), while the Global Watermark Gap stays around 37–38s. Even though the watermark trails ~37 seconds behind real time, update mode does not hold rows until the watermark passes interval.end; it emits an alert immediately in the 1.5–2.5s micro-batch where crash_count > 2, producing a p50 delay of 1.7s and p95 delay of 17.8s.

What does the query keep and lose?  
The query keeps partial crash counts in the state store for every (interval, user_id) whose interval.end >= watermark (between ~2,400 and ~3,100 state rows, peaking at ~3,200 after restart), including users with 1 or 2 crashes so a late 3rd crash can still push them over 2. Once interval.end < watermark, Spark drops that window's state to bound memory, and any record arriving more than 35 seconds behind max(event_time) is dropped.

What did the restart reuse?  
The first run failed at crash_point after Batch 17, the second run resumed automatically under the exact same Query. On restart, Spark reused the last committed Kafka offsets and the saved state-store snapshot from the checkpoint, replaying only the single uncommitted micro-batch (Batch 17) that had been written to Kafka right before the simulated crash.

Which architecture of Exercise 7 does the checkpoint behave like?  
It behaves like Architecture A (separate state file), because Spark tracks committed offsets in a separate checkpoint directory outside Kafka, so crashing between writing to Kafka and updating the checkpoint causes the uncommitted batch to replay.

### 3. The Pager

What did it ignore in your run?  
Out of 769 messages in crash_alerts, pager ignored 129 duplicate-key messages (116 updates and 13 repeats) via if key not in paged:.

Why does your architecture produce those messages?  
Architecture B produces updates because outputMode("update") emits a new message whenever a 4th or subsequent crash increments a user's count in an already-alerted interval. It produces repeats because foreachBatch writes alerts to Kafka before Spark commits that micro-batch's offset to the checkpoint, so recovering from crash_point replays the last uncommitted micro-batch.

What would the on-call engineer get without its if?  
Without "if key not in paged:", the on-call engineer would receive 769 pages for 640 problems, getting paged repeatedly for the same incident whenever extra crashes arrived in the same 10-second window or when a micro-batch replayed after a crash restart.

### 4. output of check_all
```
    1 s  query started; writing 2,000 live records/s into `logs`
         watch it in the Spark UI (http://localhost:4040 -> Structured Streaming) and the topic crash_alerts in Kafka UI
   47 s  the query stopped right after writing alerts (simulated crash)
   50 s  query restarted from its checkpoint
  131 s  260,000 records written (13,015 late); waiting until the query has processed them

THE CHECK: 260,000 log records in 130 s, 13,015 of them late (by up to 30 s);
           your query was stopped once and restarted from its checkpoint.
THE TRUTH: 640 problems (a user with more than 2 severe crashes in one 10-second interval) in 8 intervals,
           counted over every record written, late ones included.

ON-CALL ENGINEER: a page at most 20 s after the interval ends, for 95 % of the problems
  delay of the page after the interval ends             p50 1.7 s · p95 17.8 s        MET
  problems paged                                        640 of 640 (100.0 %)
  messages in crash_alerts → pages                      769 → 640
    ignored: repeats (written again after the restart)  13
    ignored: updates (a new count, same problem)        116

OPERATIONS TEAM: a correct report, at least 99 % of the rows right, late records included
  rows correct (right problem, right count)             640 of 640 (100.0 %)          MET
    missing: a problem not in the report                0
    wrong count                                         0
    extra: in the report, but not a problem             0
  read from                                             ops_view(messages)

RESULT: on-call engineer served (p95 17.8 s, needs ≤ 20 s) · operations team served (100.0 % correct, needs ≥ 99 %)
```
