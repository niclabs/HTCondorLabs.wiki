# What is Condor?

HTCondor is a specialized workload management system for compute-intensive jobs. Like other full-featured batch systems, HTCondor provides a job queuing mechanism, scheduling policy, priority scheme, resource monitoring, and resource management. Users submit their serial or parallel jobs to HTCondor, HTCondor places them into a queue, chooses when and where to run the jobs based upon a policy, carefully monitors their progress, and ultimately informs the user upon completion. 

# Where to get Condor?

You can get condor in the following link [Condor download](http://research.cs.wisc.edu/htcondor/downloads/). Although, as the link says, it is better to go native: [Condor console download](http://research.cs.wisc.edu/htcondor/instructions/). Just select your SO, the version you want to install and follow the instructions.

# Version used in the tests

The tests were made in Condor 8.4.10 for both Ubuntu and Fedora systems. Fedora systems use RedHat 7 64 bits release of Condor.

# Things to watch out

Condor has a Development and Stable release. Stable branch has the following format 8.4.X (as January, 2017), and Development branch 8.5.X. This does not mean that 8.5.X is a newer version of Condor than 8.4.X, it is just another branch. For example, in Fedora 22, in the Fedora repository you get Condor 8.5.0, that is quite an old version of Condor. As of January 2017, the newest Condor stable release is the Condor 8.4.10, that in fact is newer than Fedora's 8.5.0, but Fedora recommends upgrading it. Don't do it or you will downgrade instead of upgrade the software.