# SO YOU WANT TO MAKE AN EXERCISE?

## DECISIONS

* Which category: user mode, kernel, ELF, something new?
* Is your exercise sufficiently small or could it be broken up?  (e.g., File I/O (read) and File I/O (write) exercises in lieu of a large File I/O exercise)
* Can you easily automate stand-alone tests for your exercise?  (e.g., How would you approach testing multi-threaded processing if you have no control over the hardware executing the tests?  How could you reliably test client/server sockets without a test network?)

## BOOKKEEPING

The root-level repo holds a `README.md`.  That file is the repository for all exercises.  Challenge numbers should be three digits long: the hundreds place references the category: 1 - User Mode, 2 - Kernel, 3 - ELF, etc.  The remaining digits should be a unique number within that category.  Example:  Challenge 234 is the 34th Kernel mode challenge.

## EXERCISE CHECKLIST

[ ] (on branch "dev") Pick an available challenge number within a category and update the README.md.
[ ] Create your new exercise branch based on your ticket number (e.g., `git checkout LIDE-9`).
[ ] Create your new challenge directory: `exercises/<category>/challenge_<NNN>`
[ ] 
