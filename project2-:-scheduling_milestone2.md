## 4. Implementation
___
#### Structure and Variables
* `proc->quantum` : For checking time quantum
* `proc->allotment` : For checking time allotment
* `proc->tickets` : Represent cpu_share, 0 for mlfq_mode processes
* `proc->stride` : stride = 10,000/tickets, 0 for mlfq_mode processes
* `proc->pass` : 0 for mlfq_mode processes
* `MLFQ_tickets`, `MLFQ_stride` : `MLFQ_tickets` means the cpu share of whole MLFQ. `MLFQ_stride` means the stride of whole MLFQ.
* `stride_tickets`, `stride_pass` : They mean sum of each stride mode process' tickets and pass.
* `boosting_ticks` : Ticks for priority boosting. It increments when timer interrupt evoked and running process is in mlfq_mode

#### schedulers
* `scheduler()` : Dertermine what sub_scheduler is used(`MLFQ_scheduler()`, `stride_scheduler()`).
    * 1. `MLFQ_tickets==100` -> `MLFQ_scheduler()` is picked.
    * 2. `MLFQ_tickets!=100`, `MLFQ_pass<=stride_pass` -> `MLFQ_scheduler()` is picked.
    * 3. `MLFQ_tickets!=100`, `MLFQ_pass>stride_pass` -> `stride_scheduler()` is picked.
* `MLFQ_scheduler()` : Executes priority boost in first step if it needed. Choose the process which is in MLFQ_mode and switch to that process. It searches ptable in order of prior_level(3 loops for each level).
If there is no *RUNNABLE* process in ptable and there exists process which called `set_cpu_share(n)`, it increments `MLFQ_pass`, although it is `MLFQ_scheduler()`.
* `stride_scheduler()` : If finds and pick process which has minimum pass. Then increment this process' pass(`p->pass`) and `stride_pass`

#### trap
* `Boosting_ticks`, `proc->quantum` , `proc->allotment` increases in here, when running process is in MLFQ_mode. If the process uses all its time quantum, it calls `yield()` to give cpu to another process.

#### set_cpu_share
* If requested cpu share exceeds 80% -> reject it by return -1.
* If not, it convert MLFQ_mode process to stride_mode process and adjusts other variables.

#### yield(system call)
* System call `yield()` increases `boosting_ticks` , `proc->quantum`, `proc->allotment`, then call `yield()` function(kernel function).
* The reason why increases `proc->allotment` is that we have to avoid gaming.

## 5. Results and Analyzing
![project2_test_result](/uploads/ce29a62849b71da3132cd9370ce323a2/assignment2_test_result.PNG)

* test_mlfq 0
    -> The reason why *lev[0]:lev[1] = 1:2* is that *lev[0]'s time allotment : lev[1]'s time allotment = 5:10 = 1:2*. No process yields itself, so it does what it have to do(increment i in test code) during full quantum and allotment time.

* test_mlfq 1
    -> In this test, process yields itself repeatedly. When it calls `yield()`, `proc->quantum` and `proc->allotment` incremented. It cannot do what it have to do during full quantum or allotment time(because ticks increments before it completes its job and reach quantum, allotment time fast).

* test_stride 10 / 40
    -> Printed *cnt* s are similar. This result is reasonable. Although two processes have different cpu_share, they finally do their work before lifetime(1000 in test_stride.c).

* test_stride 81
    -> This test is rejected because requested cpu share exceeds 80.

* test_master
    -> MLFQ(compute), MLFQ(yield) maintain percentage of lev[0]:lev[1]. And *stride 10 : stride 40 = 1:4*. Because they can not completely do their job in lifetime(because of frequent switching), they do their job as their percentage.
    -> *MLFQ(compute) in test_mlfq 0 : MLFQ(compute) in test_master = 1 : 1.5*. In test_master, `yield()` increments boosting_ticks before process does the job completely. So boosting occurs frequently and *cnt* is in lev0 in longer time.

![project2_test_result2](/uploads/f2ce3ae0af5b5cd29ee32ec3d5a6fe02/project2_test_result2.PNG)

* When modify test_master.c(4 compute processes + 4 yield processes), above result is shown. In compute processes, lev[2]'s cnt is 0.
It it seems that frequent boostings caused by yield processes make compute processes stay only lev[0] and lev[1]


## 6. Limitations
* In test_master, *mlfq(compute)'s lev0 : mlfq(yield)'s lev0 = 2 : 1*. Boosting effects both processes, and it is not main cause. But process which calls `yield()` increases its allotment, quantum more often, because `yield()` increases allotment, quantum(for preventing gaming) although this process do not its job completely.
-> This situation may be handled by following way. In `yield()`, it can increase them only when global ticks(in trap.c) is odd/even. Then percentage will be closer.
