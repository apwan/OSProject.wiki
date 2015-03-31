<h1 align="center">Operating System
<br/><br/>
Design Doc for Project 1</h1>
<p align="center">Instructed by <i>Xu Wei</i></p>
<p align="center">Chen Xiaoqi, Ko Lok Sun, Wu Yijie, Zhang Hanrui<p>
<p align="center">Due on Mar. 31, 2015</p>

# [Solution](https://github.com/apwan06/OSProject/wiki/Project1)

## TASK I: KThread.join()

### Description 
Current thread call thread1.join(), and wait thread1 finish
Notice that Current thread != thread1.

### Requirment
  1. No busy waiting
  2. join() is called at most once for each thread object

### Pseudocode
```
  while(this.status != finished)
    yield();
  (Do we need to destroy the finished thread object and TCB?)
```

### Question
  1. Do we need to stop interrupt?
  2. Do we need to do some clean up? (tcb will be destroy in restoreState())
  3. Do we need to handle priority donation here?

## TASK II:  Condition Variables

### Description
Implement directly without semaphore. Lock and interrupt disable can be used

### Requirement
  1. No busy waiting
  2. Sleeper must no miss the wake up. (No preempt between wake)

### Pseudocode
```
sleep:
    add this thread to queue
    release conditional lock
    this thread sleep (removed from ready queue?)
    acquire conditional lock (sleep should only received when wake or wakeAll is called)
    (enable machine interrupt)
wake:
    (disable machine interrupt, make sure the next thread get the lock)
    if queue not empty
        queue.removeFirst().ready
wakeAll:
    while queue not empty
        queue.removeFirst().ready
```

### Question
  1. How to make sure the sleeper only waked by wake call?
  2. Will the 'enable machine interrupt' in sleep() crash the OS?
  3. Do we need to 'disable machine interrupt' in wakeAll()?

## TASK III: Alarm Class

### Description
Reimplement the waitUntil call without using busy waiting.

### Requirement
  1. No busy waiting.
  2. Put the threads in ready queue after they wait AT LEAST (NOT EXACTLY) the
  right amount of time.
  3. waitUntil will be called by more than one thread (So we need array / linked list)

### Psuedocode
```
    Create a list of pairs (thread, time)
    waitUtil:
        put (thread, waitTime) in the linked list / array
    timerInerrupt:
        check all thread in the linked list / array
        if waitTime > currentTime
            thread.ready()
        currentThread.yield()
```

### Question
  1. Do we need to sort the linked list?
  2. Is it ok without using machine interrupt.disable()

## TASK IV: Synchronous Send/Receive

### Description
one-word messages.

### Requirement
  1. No busy waiting
  2. No message buffer
  3. Send only return after a reader read the message

### Psuedocode
This task is similar to the producer-consumer model
```
    Using 1 lock with two conditional variable,
    Similar to producer consumer code in textbook
```

## TASK V:  PriorityScheduler Class

### Description
Implement priority scheduling in Nachos.

### Requirement
  1. No busy waiting
  2. Solve priority inversion problem

### Psuedocode
```
PriorityQueue:
  IDEA:
    Use a heap to construct a priority queue of threads sorted by priority, to realise insertion and pop-maximum in log(n) time.
  constructor:
	initialize the heap
  nextThread:
    pop the thread on heap top, then
    return the popped thread
  pickNextThread:
    return the thread on heap top
ThreadState:
  getEffectivePriority:
    ?
  wait for access:
    insert this thread to the priority queue
  acquire:
    ?
```

## TASK VI: Boat Problem


# Test Case
## Task I
1. A traditional thread pool, which creates many thread and joins each of them once.
1. An erroneous scheduler who joins a thread twice.
1. A chain of thread each joining the subsequent one, until a certain depth, creating a chain of waiting. The last thread exits after some sleep/delay, and all other threads should also quit properly after the delay.

##Task II
1. A database reader/writer application similar to the in-class example;
1. A bank account transaction model, let teller waiting for deposit, such that no two threads operate on the balance simultaneously and at any time the balance is nonnegative.
1. A signal/broadcaster model where the slept process is waken up immediately after a broadcast. Test such that no thread overslept.

##Task III
1. Test the offset between expected sleeping time and actual slept time.
1. Implement SleepSort in user space.

##Task IV
1. 5 Receivers wait and 2 senders came; after the racing condition, only 2 receivers got the message
1. 5 senders wait and 2 receivers came; after the racing condition, only 2 senders succeed
1. 50 senders and 50 receivers came; no one is left stuck after the racing condition.

##Task V
1. Make  priority inversion case and the system should not deadlock. 
1. Make a reader/writer case and cause a livelock, to see the system is properly stucked (i.e. the writer is livelocked)
1. Implement PrioritySort in user space.

##Task VI
1. Test the scope of information is proper.
1. Test the case when there's only many chindren, but no adult.

***

# References
1. [Example design doc](http://inst.eecs.berkeley.edu/~cs162/fa12/Nachos/elevator.html)
