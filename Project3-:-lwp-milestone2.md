## 4. Implementation
___
#### Added Structure and Variables
* `proc->sz` : all mthread and wthreads point same sz. It is start of heap allocation(called by sbrk).
* `proc->usz` : each LWP has its own usz. It is the top of LWP's own stack.
* `proc->is_thread`, `proc->tid` : mthread's is_thread, tid = 0 / wthread's is_thread = 1, tid >= 1
* `tid_alloc[64]` : for allocate unused tid
* `proc->total_tickets` : all mthread and wthreads have same total_tickets.
* `proc->tickets` : divided tickets - If set_cpu_share called, (total_tickets/num_thread+1) will be tickets of mthread and wthreads.
* `proc->num_thread` : mthread has number of its wthreads, 0 in wthread.
* `proc->ret_val` : return value of `thread_exit` is stored in `proc->ret_val`, then this value is used in `thread_join`.
* All type of variables which is relevant to stride scheduling changed from int to double because of dividing tickets.

#### thread_create
* Duplicate mthread's ofile, cwd and name.
* Duplicate other informations of mthread.(`sz`, `pgdir`, `pid`, `parent`)
wthread's parent is mthread's parent. So, mthread's parent will clean all mthread and wthreads in `wait()`.
* If caller is mthread -> created wthread's mthread is mthread itself.
If caller is wthread -> It is same as mthread calls `thread_create()`. So, created wthread's mthread is wthread's mthread not wthread itself.
* Increment mthrea's num_thread, duplicate tf, make is_thread as 1, then allocate tid.
* Pass its tid to *thread(argument of thread_create)
* Set sz and usz. Only ustack[2] is needed for passing argument of start_routine. These are stored in its own user stack.
* Reallocate total_tickets, tickets and stride because new LWP is created.(for fairness)

#### thread_exit
* mthread cannot call `thread_exit()`. So, when mthread call it, panic is called
* Close all ofiles of wthread if exist and make its directory 0
* Store ret_val(argument of thread_exit) to curproc->ret_val. It will be read in `thread_join` later.
* Wake its mthread. Then, mthread will clean wthread's resources in `thread_join()`.
* Decrease mthread's num_thread.
* Reallocate mthread and wthreads' tickets because number of thread is changed.
* Make this wthread's state as ZOMBIE, then call `sched()`

#### thread_join
* Only mthread can call thread_join. So, when wthread call it, panic is called.
* mthread repeatedly search ptable. If p->state==ZOMBIE(wthread called thread_exit) -> return stored p->ret_val to *retval(argument of thread_join), free its kstack and clean other variables, finally change wthread's state to UNUSED. If wthread doesn't called thread_exit yet, mthread sleeps on chan. Then wake up when wthread calls wakeup1(p->mthread) in `thread_exit()`.

#### exit
* Close all open files of mthread and wthreads
* Traverse ptable, find LWP which has pid of curproc which called exit(). If this LWP's state is not UNUSED(not called `thread_join()` yet), change it to ZOMBIE. These ZOMBIE LWPs will be cleaned in `wait()`
* Adjust the tickets and MLFQ_stride because LWPs are scheduled out.
* Jump into the scheduler, never to return.

#### fork
In POSIX, if wthread calls `fork()`, forked LWP's parent will be calling wthread's mthread. But I focused given test code's demand. So, forked LWP's parent will be wthread which called fork(). In fork, `np->usz = curproc->usz` is added. Because two LWPs should have same usz.

#### exec
* If wthread call `exec()`, it will work as a mthread from now on.
And its original mthread will work as a wthread from now on.(by changing its is_thread to 1)
* For avoiding scheduling of other wthreads, make call mthread and wthreads ZOMBIE. Because if other wthreads or mthread scheduled -> freevm(oldpgdir) will be called several times.
* Allocate 63 more userstacks for wthreads. wthreads will find its own stack using its tid.(sz = curproc->usz + (uint)(2xPGSIZEx(np->tid)) in `thread_create()`)
* Figure below shows the result of exec and sbrk.

![memory_figure](/uploads/6c35f9d4fd53a66f67d94433e5858ca0/memory_figure.png)

#### wait
Wait for a child LWP to exit and return its pid. Clean up all wthreads whose parent is curproc(which called wait()). Return -1 If this process has no children.
* Clean up all ZOMBIE(exit or thread_exit made it zombie) wthreads.
* Find child which is mthread, then clean up it, then return its pid. wthread which called `exec()` is now mthread. So, it will be cleaned up in this section.

#### sbrk / growproc
When user calls `sbrk(n)` system call, `growproc(n)` will be called in sbrk. This situation is for heap allocation. User can allocate heap by sbrk, and use heap section. In growproc, we have to make all mthread and wthreads which share same pid point same sz.

#### kill / pipe / sleep
* kill function uses pid as its argument. Because all mthread and wthreads share same pid, kill executed properly without edition.
* pipe uses fd. When thread_create called, all file descriptors are duplicated from mthread to wtrhead. So pipe also executed properly without edition.
* sleep wraper function calls sleep(&ticks, &tickslock) in its body. So, sleep also executed properly without edition.

#### set_cpu_share
* Adjust some values of processes. total_tickets is n, tickets is n/num_thread+1.
* Adjust other variables like MLFQ_tickets, stride_tickets, MLFQ_pass, stride_pass, pass of all processes.

#### Relation flow
Figure below shows 4 system calls's(`exit()`, `wait()`, `thread_exit()`, `thread_join()`) relations

![relations](/uploads/c15a76c51929d57f244edba4c64077b3/relations.PNG)

## 5. Test Results and Analyzing
___

![test0_3](/uploads/f0086ce87e9985863b10f835e92a6100/test0_3.PNG)
-> test 0 ~ 3

* test 0 : racingtest<br>
-> racingtest makes 10 threads, and each thread increases *gcnt* concurrently. There is race condition because global variable *gcnt* which is shared among LWPs is used. So result(13087669) do not exceeds (the number of iteration*10)(100000000*10).
* test 1 : basictest<br>
-> In basictest, print running LWP's tid in random time. Order is not important. But each tid should be printed 5 times exactly.
* test 2, 3 : jointest1/2<br>
-> In jointest, we can see whether `thread_join()` executed properly by checking its retval. 

![test4](/uploads/f65e75e8c25db3393e64b33b649c1d9d/test4.PNG)
-> test 4

* test 4 : stresstest<br>
-> test4 create 10 wthreads, call `thread_exit()` in each wthreads 10 times, then join these wthreads. Iterate this execution 35000 times while printing nstress / 1000.

![test5_11](/uploads/1d532b173b4a4d964d55ad041b37f909/test5_11.PNG)
-> test 5 ~ 11

* test 5 : exittest1<br>
-> In exittest1, created wthreads are in infinite loop. But when exittest return 0 after success of 10 `thread_create()`, main calls `exit()`, then all wthreads's state will be zombie. That is success of this test.
* test 6 : exittest2<br>
-> In wthread which created first, it calls `exit()`. Then All mthread and wthreads(if created) turn into ZOMBIE. That is success of this test.
* test 5 / 6<br>
-> main was in `wait()` waiting all child LWPs exited, then clean up them.
* test 7 : exectest<br>
-> In exectest, the wthread which created first calls `exec("echo", args);`. Then this wthread changes as mthread and call `exit()` in the last of echo. So, all original mthread and wthreads(if created) turn into ZOMBIE. Then, main will clean up these LWPs in `wait()`.
* test 8 : sbrktest<br>
  -> sbrktest  tests whether wrapper function sbrk works properly. It allocates heap region, then put some values to there. If growproc in sbrk works properly, all values would put properly. 
* test 9 : killtest<br>
-> If wthread calls `kill(getpid())`, it will kill itself. Then all killed LWPs will be cleaned in main.
* test 10 : pipetest<br>
-> pipetest tests whether pipe among LWPs shared properly. If we handle file sharing properly, this test will be succeed.
* test 11 : sleeptest<br>
-> sleeptest tests whether LWP works properly when it calls `sleep(int n)`. It will work properly without editing sleep system call, if we made `thread_create()` and `thread_exit()` work correct.

![test12_14](/uploads/14ebe1a12add806f8e2359416a5a7666/test12_14.PNG)
-> test 12 ~ 14

* test 12 : stridetest1<br>
-> In stridetest1, parent process(has cpu_share 10) and child process(has cpu_share 50) create 10 wthreads individually. Then parent process and its wthreads would have 10/11 tickets each, and child process and its wthreads have 50/11 tickets each. All 22 LWPs work its job while scheduled by stride policy. So child group's count will be about 5*(parent group's count).

* test 13 : stridetest2 <br>
-> stridetest2 works like stridetest1. So child group's cnt : parent group's cnt ~= 3 : 1.

* test 14 : forktest <br>
-> forktest tests whether wthread can fork child properly. Test demands forked child's parent is wthread which called `fork()`. Because I focused testcode's demand, can succeed this test. If I focused POSIX's fork implementation, may not succeed.

![test_scheduler](/uploads/594a9dcf5f7478758e1bdf556f135a95/test_scheduler.PNG)
-> scheduling test

* schedulingtest <br>
-> Tests of project2 works properly in project3. I can check whether LWPs interacts with the schedulers that I made in project2.

## 6. Corner Case Handling and Limitations
* If mthread calls `thread_exit()`, return `panic("mthread cannot call thread_exit()");`
* If wthread calls `thread_join()`, return `panic("wthread cannot call thread_join");`
* If wthread calls `thread_create()`, it works same as mthread calls thread_create. So, created wthread's mthread would be mthread of wthread which called `thread_create()`
* In the case of pthread, it is possible to set the stack size, detach status,scheduling policy, etc. through attributes. However, in this project, it is just aimed to create a joinable LWP with the same properties as the normal process.