

# Solution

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
wake:
    if queue not empty
        queue.removeFirst().ready
wakeAll:
    while queue not empty
        queue.removeFirst().ready
```
## TASK III: Alarm Class
Make the waitUntil call no busy waiting
## TASK IV: Synchronous Send/Receive
one-word messages.
```
    Using 1 lock with two conditional variable,
    Similar to producer consumer code in textbook
```

## TASK V:  PriorityScheduler Class
Implement priority scheduling in Nachos.

## TASK VI: Boat Problem


# Test Case

***

# References