## 1. Process and Thread
___
#### Process
Process is a running program. It has its own address space(Code, Data, Stack, Heap). Processes cannot access others' data, and executed seperately.
#### Thread
Thread is also a running program. But they are different from process in terms of sharing the same address space and thus can accessing the same data. One other major difference between thread and process is stack. In a multi-threaded process, each thread runs independently and may call into various routines to do whatever work it is doing. Instead of a single stack in the address space, there will be one stack per thread.

## 2. POSIX thead
___
#### `int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg)`
* Starts a new thread in the calling process.
* The memory location pointed by **thread*(first argument) is set to the thread ID of the newly created thread
* *attr* argument is used to customize various thread attributes. If it is NULL, basic attribute is allocated.
* The new thread starts execution by invoking `start_routine();` with the sole argument `arg` passed by calling process.
* When a thread is created, there is no guarantee which will run first : the new thread or the calling process.
* Thread terminates in one of the following ways
  * It calls `pthread_exit()`
  * It returns from `strart_routine()`
  * It is canceled by `pthread_cancel`
  * Any of the threads in the process calls `exit()`, or the main thread(process) performs a return from `main()`. This causes the termination of all threads in the process
* Return 0 on success, error number on failure.

#### `int pthread_join(pthread_t thread, void **ret_val)`
* Waits for the thread specified by *thread* to terminate. If that thread has already terminated, then `pthread_join()` returns immediately. The thread specified by *thread* must be joinable.
* If we are not interested in a thread's return value, we can set *ret_val* to NULL.
* If *ret_val* is not NULL, then the exit status of the target thread is copied to *ret_val*
* Return 0 on success, error number on failure.

#### ` void pthread_exit(void *ret_val)`
* Terminates the calling thread and returns a value via *ret_val* that is available to another thread in the same process that calls `pthread_join()`
* The calling thread will block until the specified thread calls pthread_exit, returns from its start routine, or is canceled.
* This function does not return to the caller.

## 3. Design Basic LWP Operations for xv6
___
#### `int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg)`
* Each process has a thread id called 'tid', and deault is 1.
* Copies all information of calling process. But only stack address is specially handled. Allocates thread's own stack address in calling process' address space.

#### `int thread_join(thread_t thread, void **retval)`
Waits the thread specified by the first agrument to terminate. Then cleans up the resources allocated to the thread(ex. page table, allocated memory). Receive the return value of thread through `thread_exit()`

#### `void thread_exit(void *retval)`
Gets return value of thread, then passes it to `thread_join()`

## Milestone2(Implementation, result&analyzing, corner cases, limitation)
* <https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014004866/wikis/project3-:-lwp-milestone2>