Welcome to the OSProject wiki!

## Notes on Project 1
* Eclipse run configuration:
    1. set main class to `nacho.machine.Machine`.
    2. Set program arguments `-d t` to print thread debug information.
<br/>
* Nachos code:
    1. ThreadedKernel.initialize() creates new KThread (_main_ #0), and the first KThread will fork an idle KThread (_idle_ #1) that runs when other threads all blocked.  
    2. In KThread.fork(), if the interrupt has already been disabled(e.g., when _idle_ forks), then it will still be disabled after restore().
    3. Before calling `sleep()`, the interrupt should be disabled. And the method `begin()` (called in `runThread()`) will restore the interrupt.

## Links
* [Project 1 initial design] (https://github.com/apwan06/OSProject/blob/master/submit/proj1-initial-design.pdf)
* [Project 1 final design](https://github.com/apwan06/OSProject/wiki/Project1)
