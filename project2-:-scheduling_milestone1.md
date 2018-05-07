## 1. Introduction
___
This page describes design overview of xv6's modified scheduler. MLFQ(Multi-level feedback queue) and  Stride scheduling are mixed to make a new scheduler.

## 2. Prerequisite
___

#### MLFQ(Multi-level feedback queue) scheduling
* 3-level feedback queue with each queue applying the round robin scheduling.
    * Highest priority queue : 1tick
    * Middle priority queue : 2ticks
    * Lowest priority queue : 5ticks
* Each queue has different time allotment.
    * Highest priority queue : 5ticks
    * Middle priority queue : 10ticks
* Priority boosting is required to prevent starvation or gaming.(every 100ticks)
* MLFQ should always occupy at least 20% of CPU share.

#### Stride scheduling
* If a process calls the system call ```cpu_share()```, we have to allocate a certain amount of CPU share to this process.
* The total sum of CPU share requested from processes in the stride queue can not exceed 80% of CPU time. Exception hanling is needed.

## 3. Design Overview
___

#### First step(without cpu_share)
* Before the system call ```cpu_share()``` is called, default scheduler is MLFQ.
* All processes are scheduled by MLFQ scheduler.
* It means that only MLFQ uses 100% of cpu.

#### Second step(with cpu_share)
* Assume that some processes call the system call `set_cpu_share()`, and they all request 40% of cpu time.
* From now on, `MLFQ_scheduler` and `stride_scheduler()` are the member of whole `scheduler()`.
* `MLFQ_scheduler()` will get 60 tickets and `stride_scheduler()` will get 40 tickets.
* `scheduler()` checks the stride and pass value of `MLFQ_scheduler()`&`stride_scheduler()`, and determines what to executed.
* If `MLFQ_scheduler()` is choosed -> `MLFQ_scheduler()` schedules the processes which are in the feedback queue.
* If `stride_scheduler()` is choosed by `scheduler()` -> `stride_scheduler()` schedules the processes which are in the stride mode(processes which called `cpu_share()`).

## Milestone2(Implementation, result&analyzing, limitations)
* <https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014004866/wikis/project2-:-scheduling_milestone2>
