<h1 align="center">Operating System
<br/><br/>
Design Doc for Project 1</h1>
<p align="center">Instructed by <i>Xu Wei</i></p>
<p align="center">Chen Xiaoqi, Ko Lok Sun, Wu Yijie, Zhang Hanrui<p>
<p align="center">Due on Mar. 31, 2015</p>

# [Solution](https://github.com/apwan06/OSProject/wiki/Project1)

## TASK I: KThread.join()
```
    Current Thread wait this thread to finish

    wait until the this thread stop
    while(not this thread finish)
    yield();
    (Do we need to destroy the finished thread object and TCB?)
````
## TASK II:  Condition Variables
Implement directly without semaphore.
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
## TASK III: Alarm Class
Make the waitUntil call no busy waiting
```
    Create a list of pairs (thread, time)
    waitUtil:
        put (thread, waitTime) in the list (Do we need to sort the list?)
    timerInerrupt:
        check all thread in the queue
        if waitTime > currentTime
            thread.ready()
        currentThread.yield()
```
## TASK IV: Synchronous Send/Receive
one-word messages.
```
    Using 1 lock with two conditional variable,
    Similar to producer consumer code in textbook
```

## TASK V:  PriorityScheduler Class
Implement priority scheduling in Nachos.
```
PriorityQueue:
  IDEA:
    Using insertion sort to maintain the sorted property
    (highest priority with longest waiting time at head)
  constructor:
    create a linked list to store threads
  nextThread:
    pop the thread on head
    return the popped thread
  pickNextThread:
    return the thread on head
ThreadState:
  getEffectivePriority:
    ?
  wait for access:
    insert to the linked list, check from the bottom
    (if nextItem's priority >= my priority, insert behind it, as nextItem have longer waiting time)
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
