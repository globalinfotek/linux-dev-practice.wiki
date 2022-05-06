# SO YOU WANT TO MAKE AN EXERCISE?

## DECISIONS

* Which category does your exercise fall under?
    * user mode programming
    * kernel programming
    * ELF-parsing
    * something new?
* Is your exercise sufficiently small or could it be broken up?
    * File I/O (read) and File I/O (write) exercises in lieu of a large File I/O exercise
* Can you easily automate stand-alone tests for your exercise?
    * How would you approach testing multi-threaded processing if you have no control over the hardware executing the tests?
    * How could you reliably test client/server sockets without a test network?
    * Could you effectively validate your exercise without a code review?

## BOOKKEEPING

The root-level repo holds a `README.md`.  That file is the repository for all exercises.  Challenge numbers should be three digits long: the hundreds place references the category: 1 - User Mode, 2 - Kernel, 3 - ELF, etc.  The remaining digits should be a unique number within that category.  Example:  Challenge 234 is the 34th Kernel mode challenge.

## EXERCISE CHECKLIST

Following a standard layout and naming convention will help users as they proceed from one exercise to another.

- [ ] (on branch "dev") Pick an available challenge number within a category, update the README.md, commit and push to `dev`.
- [ ] Create your new exercise branch based on your ticket number (e.g., `git checkout -b LIDE-9`).
- [ ] Create your new challenge directory: `exercises/<category>/challenge_<NNN>`
- [ ] Within that challenge directory, create:
    * `NNN_source.c` (or some similar "Put your code here" source file)
    * `dist` directory (keep the challenge directory free of clutter: object code, binaries, etc)
    * `Makefile` (or a similar build solution.  Try to make the user's build command the default so they just have to `make`)
    * `README.md` (Tell them what they need to know about this challenge.  Recommended sections: Description, Details, Testing.)
    * `solution` directory (should hold an example code solution and considerations.  E.g., `<NNN>_example.c` and `README_solution.md`)
    * `test` directory (or a similar repository for test code.  Test functionality has already been added to the CDE for your use.)

