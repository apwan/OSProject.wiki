## Problem
1. Implement KThread.join()
2. Implement condition variables directly
3. Complete the implementation of the Alarm class
4. Implement synchronous send and receive of one word messages
5. Implement priority scheduling in Nachos by completing the PriorityScheduler class
6. Solve Boating problem

## Solution
1. Implement KThread.join()
wait until the currentThread stop
while(currentThread.status != statusFinished)
yield();
switch to next thread
????
destroy the TCB
toBeDestoryed = this 
## Test Case