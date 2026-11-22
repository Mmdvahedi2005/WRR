# Academic Report — Exercise 1: Weighted Round Robin

> Independent English report. Technical basis: `src/wrr_scheduler.py` and `tests/test_wrr_scheduler.py` on `Exercise-1-WRR`.

**Student:** Mohammad Vahedi  
**Course:** Operating Systems / CPU Scheduling  
**Status:** Content draft; final DOCX/PDF pagination and page-count verification remain pending.

## 01. Abstract

This report examines Weighted Round Robin using the implementation in the project branch. It explains Classical and Interleaved variants, task modeling, discrete-event simulation, performance metrics, and automated tests.

Numerical claims are limited to values explicitly documented in the branch README. Other scenario values must be obtained from a fresh execution.

## 02. Introduction

Concurrent workloads compete for limited processor time. Equal allocation is not always appropriate because tasks may have different service requirements or importance.

WRR controls relative service allocation through task weights and provides a measurable weighted-sharing policy.

## 03. Problem Statement

Ordinary Round Robin gives ready tasks equal turns. This is insufficient when workloads require different relative shares.

The exercise studies how a task's weight changes the number of quanta it may receive in each round.

## 04. Objectives

The objectives are to explain WRR, distinguish Classical and Interleaved variants, analyze simulator inputs and outputs, evaluate metrics, and document tests.

The key questions concern proportional service and the effect of interleaving on the first response of light-weight tasks.

## 05. Scope and Assumptions

The repository contains a discrete-time simulator. Each task has a name, weight, burst, and arrival time. Weight and quantum must be positive; burst and arrival must be non-negative.

These results describe the stated model and should not be treated as direct measurements of a production operating system or network device.

## 06. Scheduling Fundamentals

A scheduler selects a ready task. A quantum limits the service in one visit; burst is total requested CPU service; arrival defines eligibility.

Response, waiting, turnaround, and completion are different measures and must be defined consistently.

## 07. WRR Definition

Weighted Round Robin assigns a positive integer weight to each task. In the classical variant, a task with weight w may receive up to w quanta in one round unless it completes earlier.

Weights define target relative shares. Basic WRR does not inherently guarantee deadlines.

## 08. Weight Interpretation

For weights 3, 2, and 1, target long-run proportions under continuous backlog are 50%, 33.3%, and 16.7%.

These ratios are not guaranteed finite-run completion proportions; arrivals and early completion affect observed shares.

## 09. Classical WRR

The classical variant visits tasks in input order. Each eligible task receives up to its weight in quanta or until its burst completes.

Its main advantage is simplicity. Consecutive quanta for a heavy task can delay the first service of a light task.

## 10. Interleaved WRR

IWRR distributes quanta across sub-rounds from one to the maximum weight. Each sub-round serves tasks whose weights reach that index.

Interleaving can reduce first-service latency for light tasks, but waiting, completion, and context-switch overhead still need measurement.

## 11. Task Structure

WRRTaskSpec is an immutable data structure containing name, weight, burst, and arrival.

Unique names and valid numeric values prevent malformed task definitions from entering the scheduling loop.

## 12. Input Validation

The code rejects blank names, invalid weights, negative burst or arrival, empty task lists, duplicate names, invalid quantum, negative switch cost, and unknown variants.

Input validation is part of the algorithm contract and should be covered by automated tests.

## 13. Simulation Lifecycle

The simulator tracks remaining burst and builds the ready set at the current clock. If no task is ready, time advances to the next arrival and an IDLE interval is recorded.

Start and end events are retained for Gantt generation and result analysis.

## 14. Dynamic Arrivals

Tasks may arrive at different times and cannot execute before arrival. The processor is idle when no unfinished task is ready.

IDLE time must be distinguished from execution and context-switch overhead.

## 15. Time Quantum

Smaller quanta may improve responsiveness but increase scheduling overhead. Larger quanta reduce overhead but may delay other tasks.

The final slice may be shorter than the configured quantum because the implementation uses the remaining burst when it is smaller.

## 16. Context-Switch Cost

The context_switch parameter models the cost of changing the running task. The simulator records this interval as CS.

This is an experimental parameter, not a measured operating-system constant.

## 17. Performance Metrics

The simulator reports makespan, waiting, response, turnaround, slices, CPU utilization, idle time, and context-switch count and duration.

No single metric is sufficient to establish overall superiority.

## 18. Response Time

Response time is first_start minus arrival. It measures how long a task waits before receiving its first service.

Lower response does not necessarily imply lower total waiting or turnaround.

## 19. Waiting and Turnaround

Turnaround is completion minus arrival. Waiting is turnaround minus CPU burst.

This definition assumes burst is total CPU service and excludes time before arrival.

## 20. CPU Utilization

The implementation calculates utilization as total burst divided by makespan. Idle intervals and context-switch intervals can lower the ratio.

A production model would need to represent I/O, interrupts, and kernel activity.

## 21. Jain Fairness Index

The standard Jain index is the square of the sum divided by the number of values times the sum of squares. Values closer to one indicate greater equality.

The repository filters positive values and computes the index on weight-normalized rate ratios; this detail matters when interpreting the metric.

## 22. Inter-Service Bound

The helper theoretical_max_wait_bound sums other task weights times the quantum and adds context-switch overhead for other tasks.

This is a bound under continuous-backlog assumptions, not total waiting time or a deadline guarantee.

## 23. Scenario S1

S1 uses P1(weight 3, burst 5), P2(weight 2, burst 4), and P3(weight 1, burst 3), all arriving at zero with quantum one.

The branch README reports Classical makespan 12, average waiting 6.0, average response 2.67, Jain 0.990; Interleaved makespan 12, waiting 7.0, response 1.00, Jain 0.968.

## 24. S1 Interpretation

Both variants complete 12 units of burst in 12 units of elapsed time in the documented baseline. Their main difference is service ordering and first response.

IWRR has lower reported average response but higher average waiting in this sample; evaluation must be multi-dimensional.

## 25. Scenario S2

S2 uses weights 3, 2, and 1 with bursts 18, 12, and 6, aligning requested service with the weight ratio.

This finite workload is not identical to an indefinitely backlogged system.

## 26. Scenario S3

S3 uses weights 8, 2, 1, and 1 with bursts 16, 6, 4, and 4 to examine high weight skew.

First-service time, Gantt fragmentation, and completion times should be taken from a fresh run.

## 27. Scenario S4

S4 has arrivals at times 0, 2, 4, and 16 with quantum two. It examines late arrivals and changes in the ready set.

No task may execute before arrival, and idle intervals must be visible in the trace.

## 28. Quantum Sensitivity

The code sweeps quantum values 1, 2, 3, 4, 6, and 8 on S2 with context-switch cost one.

Numerical conclusions should be generated from JSON output; the experiment illustrates overhead-responsiveness trade-offs.

## 29. Reproducibility

run_all_scenarios executes the standard workloads and can write results to JSON when an output path is supplied.

Record Python version, command, source commit, inputs, and output file to make experiments reproducible.

## 30. Unit Tests

Tests cover baseline behavior, IWRR first response, proportional workloads, dynamic arrivals, context-switch accounting, partial final slices, zero bursts, waiting-bound calculation, and invalid inputs.

Unit tests do not prove all possible behaviors, but they document key contracts and edge cases.

## 31. Fair Comparison Design

A fair comparison uses identical inputs, quantum, task ordering, and metric definitions. Only the scheduling policy should change.

Seeded randomized tests, high-load cases, and additional edge cases can strengthen coverage.

## 32. Computational Complexity

Runtime depends on tasks, rounds, and service quanta. IWRR traverses sub-rounds up to the maximum weight.

Very large weights can increase traversal work. Precise complexity claims require formal analysis and profiling.

## 33. Advantages and Applications

WRR offers a simple way to configure relative service shares and can be useful in packet scheduling, multi-tenant services, and weighted resource allocation.

Practical use requires clear rules for weight selection, service units, empty queues, and latency targets.

## 34. Limitations

Classical WRR may delay first response for light tasks. Fixed weights do not adapt automatically to changing load, and basic WRR is not deadline-aware.

Hard real-time use requires separate deadline, worst-case execution-time, and schedulability analysis.

## 35. Comparison with Round Robin

Ordinary Round Robin gives ready tasks equal turns. WRR changes the number of quanta per round according to task weights.

Equal weights make the share policy approach RR. Number of quanta and quantum duration are separate parameters.

## 36. Execution Guide

The branch README documents `python3 src/wrr_scheduler.py` to run the simulator and `python3 -m unittest tests/test_wrr_scheduler.py -v` to run tests.

Keep JSON results and figures associated with the same source version for traceability.

## 37. Gantt Interpretation

A Gantt chart shows task execution along a time axis. Each block is a service interval and each row identifies a task.

IDLE and CS intervals should be labeled separately. A Gantt chart alone does not prove fairness or superiority.

## 38. Scientific Validity

S1 values in this report are quoted from the branch README. Unverified numerical results for other scenarios are not fabricated.

If a fresh execution differs from documented values, investigate and report the discrepancy with code version and environment.

## 39. Future Work

Possible extensions include deadlines, adaptive weights, dynamic priorities, stochastic arrivals, and I/O modeling.

Each extension should have an independent workload, tests, and measurable acceptance criteria.

## 40. Conclusion

WRR controls relative service through weights. Classical WRR is direct; IWRR spreads service across sub-rounds.

For S1, IWRR has lower average response but higher average waiting. Selection should follow system objectives and multiple metrics.

## 41. References and Appendices

The primary source is the code and tests on Exercise-1-WRR. Further theoretical reading should cover operating-system scheduling, Jain's fairness index, and Weighted Fair Queueing.

Verify complete bibliographic details before formal academic submission. Key terms include WRR, IWRR, burst, quantum, makespan, and Jain index.
