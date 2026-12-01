# MiniOS Simulator: Capstone Report

**Name:** smriti arya  |  **Course:** Operating Systems  |  **Tools:** Python 3, Bash, matplotlib (Ubuntu on WSL)

## 1. Problem statement
Operating systems must share scarce resources (CPU, memory, devices) among competing processes.
Choosing the wrong policy leads to long waits, thrashing, deadlock or excessive disk-head movement.
This project builds one integrated simulator that models four resource-management functions on shared datasets,
so the policies can be compared with identical inputs and measured with standard metrics.

## 2. System design (Phase 1)
**Modules:** process scheduling, memory management, deadlock avoidance, storage (disk) scheduling, reporting.

```
 run.sh -> main.py (menu / --batch)
              |
   +----------+-----------+-----------+------------+
   scheduler   memory      deadlock    storage      reporter
   (FCFS SJF   (FIFO LRU   (Banker's)  (FCFS SSTF   (tables, CSV,
    PRIO RR)    OPT)                    SCAN CSCAN)  charts)
   +----------+-----------+-----------+------------+
              |
        utils: loaders, validation, logging
              |
   data/ (inputs)   logs/activity.log   output/ (tables, charts, traces)
```

**Workflow:** load file -> validate -> run algorithm(s) -> log -> compute metrics -> table/chart -> summary.

**Data structures**
| Data | Structure |
|---|---|
| Process | dataclass `Process(pid, arrival, burst, priority)`; ready queue = list / `deque` (RR) |
| Page replacement | reference string `list[int]`; frames = `deque` (FIFO), recency-ordered list (LRU), look-ahead index (Optimal) |
| Banker's | `available[]`, `max[][]`, `allocation[][]`, derived `need[][]`, `work[]`, `finished[]` |
| Disk | head position, disk size, request list, service path `list[int]` |
| Results | each algorithm returns a plain dict so the reporter, menu and tests reuse the same output |

**Implementation plan:** utils and menu -> scheduler -> memory -> Banker's -> disk -> reporter and Bash scripts -> tests -> documentation.

## 3. Implementation (Phase 2)
Every algorithm is a reusable function returning a result dictionary (no printing inside the algorithm).
Bash integration: `run.sh` (environment check), `gen_data.sh` (seeded dataset generation), `batch_run.sh` (batch driver with `tee`),
`archive_results.sh` (time-stamped archive), plus `subprocess` calls from Python for a host snapshot (`uptime`, `free`, `ps`) and archiving.

## 4. Analysis and comparison (Phase 3)
Each module runs the **same dataset through every algorithm**.

### 4.1 CPU scheduling (RR quantum = 3)
| Dataset | FCFS WT | SJF WT | Priority WT | RR WT |
|---|---|---|---|---|
| small (4 processes) | 5.75 | **5.25** | **5.25** | 8.50 |
| convoy (one long job first) | 20.60 | 20.20 | 20.40 | **7.40** |
| random (8 processes, seed 42) | 25.25 | **19.50** | 23.25 | 33.75 |

Charts: `output/scheduling_*.png`, Gantt charts `output/gantt_*.png`.

**Observations**
- SJF gave the lowest average waiting time on the small and random sets, as theory predicts (shortest-first minimises average wait), but it is non-preemptive here, so on the convoy set it could not escape the long job that arrived first.
- On the convoy dataset Round Robin cut average waiting time from about 20 to 7.4, because short jobs no longer wait behind the 24-unit process.
- On the random set Round Robin was the *worst* (33.75): with long bursts and a small quantum, every job is repeatedly pushed to the back of the queue and finishes late. RR trades waiting time for responsiveness and fairness; it is not simply better.
- Throughput and CPU utilisation are equal across algorithms (same total work, no idle time), so waiting and turnaround time are the discriminating metrics.

### 4.2 Page replacement (3 frames)
| Dataset (length) | FIFO | LRU | Optimal |
|---|---|---|---|
| belady string (12) | 9 | 10 | **7** |
| textbook string (20) | 15 | 12 | **9** |
| random string (30) | 18 | 16 | **13** |

Faults vs. frames (1..7) from `output/memory_*_sweep.png`:
- belady: FIFO `12,12,9,10,5,5,5`, LRU `12,12,10,8,5,5,5`, Optimal `12,9,7,6,5,5,5`
- textbook: FIFO `20,15,15,10,9,6,6`, LRU `20,17,12,8,7,6,6`, Optimal `20,13,9,8,7,6,6`

**Observations**
- Optimal is a lower bound in every case (it needs future knowledge, so it serves as a benchmark rather than a usable policy).
- LRU stays close to Optimal and beats FIFO on the textbook and random strings.
- **Belady's anomaly** is reproduced: FIFO goes from 9 faults with 3 frames to 10 with 4 frames. LRU and Optimal are stack algorithms and never show this behaviour.
- On the belady string at 3 frames LRU (10) was worse than FIFO (9), which shows that no practical policy wins on every reference pattern.

### 4.3 Deadlock avoidance (Banker's algorithm)
- `banker_safe.json` (5 processes, 3 resource types): SAFE, sequence P1 -> P3 -> P4 -> P0 -> P2.
- Request P1 = (1,0,2): **granted**, the state remains safe.
- `banker_unsafe.json`: **UNSAFE**; P0, P1, P2, P3 cannot finish because no process's remaining need fits the available vector.
- The test suite also checks the textbook cases: a request exceeding the maximum claim is denied, a request exceeding availability must wait, and a request that would create an unsafe state (P0 asks (0,2,0) after the P1 grant) is denied.

### 4.4 Disk scheduling (total head movement, tracks)
| Dataset | FCFS | SSTF | SCAN | C-SCAN |
|---|---|---|---|---|
| classic (head 53, 8 requests) | 640 | **236** | 331 | 382 |
| heavy (head 100, 12 requests, downward) | 1482 | **344** | 350 | 509 |

**Observations**
- FCFS is by far the worst because it ignores request locations.
- SSTF minimises movement here but can starve far-away requests under a steady stream of nearby ones.
- SCAN is close to SSTF and gives bounded waiting; C-SCAN pays extra movement (the return sweep) in exchange for more uniform wait times.

## 5. Testing and reliability (Phase 4)
34 automated tests (`tests/test_all.py`), all passing (`output/test_results.txt`).

| Category | Examples | Result |
|---|---|---|
| Valid | known FCFS values, textbook page-fault counts (15/12/9), textbook disk totals (640/236/331/382), Banker's safe sequence | pass |
| Boundary | single process, CPU idle gap between arrivals, one frame, one disk request | pass |
| Invalid | missing file, negative burst, non-numeric value, duplicate PID, bad header, quantum 0, 0 frames, malformed JSON, request outside the disk, allocation > max | rejected with a clear message |
| Banker's requests | granted, must wait, unsafe-denied, exceeds claim, bad process id | pass |

**Reliability:** all input passes through validating loaders that raise `ValidationError`; the menu catches it, prints a readable message and keeps running.
Numeric prompts re-ask until valid. A last-resort handler logs unexpected exceptions with a traceback.
**Logging:** `logs/activity.log` records each menu choice, file loaded, algorithm result, saved artefact, warning and error with a timestamp.
Batch mode skips a bad dataset, logs it and continues.

## 6. Demonstration and documentation (Phase 5)
Run `bash run.sh`, choose each option in turn, then run `bash scripts/batch_run.sh` to show the integrated pipeline.
Evidence: README, `output/` traces, charts, `logs/activity.log` and screenshots (see `screenshots/`).

## 7. Conclusion, limitations and future work
The simulator shows that no single policy wins everywhere: SJF is best for waiting time but needs burst estimates and can starve long jobs;
RR is fair but sensitive to the quantum; LRU approximates Optimal at moderate cost; SSTF and SCAN beat FCFS on disks but differ on fairness.
Limitations: no preemptive SJF (SRTF), no contiguous or segmented memory allocation, single-disk model.
Future work: SRTF and multilevel queues, paging with a TLB model, a live process monitor fed by the Bash snapshot, and a Tkinter or web front end.
