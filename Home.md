# Weekly Progress
***
#### Week 1 (September 9th - 15th, 2018)
* Made a Github repository for this project, and added other member of group as collaborator.
* Identified implementation module of CoDel inside /include/net/codel_impl.h
* Modified the default Interval time from 100 milliseconds to 30 milliseconds, according to the recommendation of the paper.
#### Week 2 (September 16th - 22nd, 2018)
* Learning and exploring ways to recompile and test a Linux kernel.
* Reading the paper at https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7947857
* Installing Flent in Ubuntu 18.04 LTS running Kernel version 4.15.0-34-generic
* Installing the Ubuntu packages netperf and iperf and installing matplotlib using pip/pip3
* Reading Flent documentation at https://flent.org/contents.html
#### Week 3 (September 30th - October 6th, 2018)
* understanding about how the Codel implements inverse square root in linux kernel using Bitwise Shift operations in kernel 4.15.0
* Examining how the inverse square root was implemented using the iterative Newton-Raphson method.
* Examining how we can implement the reciprocal of "count" using the Bitwise shift operations
* Studying the Flent (flexible network tester) documentation at https://flent.org/contents.html.
#### week 4 (October 21st - 27th, 2018)
* Identified dependencies of the codel_Newton_step function and the rec_inv_sqrt variable.
* Modified the code inside the codel_Newton_step function.
* Compiled the entire kernel 4.15.0-34 without facing any compile time errors.
* Unsolved issues: 1) Testing kernel code without compilation of entire kernel.
                   2) How to plug the new kernel inside the testbed machines.
#### week 5 (October 28st - November 3rd, 2018)
* Modified scripts that need to run on client.
* First hands on with Flent TestBed.
#### week 6 (November 4th - November 10th, 2018)
* Ran testing on the Flent testbed for the both CoDel and Modified Codel for both TCP and UDP flows.
* Obtained the results in the form of flent.gz files.
* Started preparing documentation.