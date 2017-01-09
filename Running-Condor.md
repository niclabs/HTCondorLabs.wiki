Condor daemons runs as root by default, so every Condor command is better to be called as root user.

# Shutting down the computer

If you shut down your computer, Condor will obviously stop. When booted up again, you will have to start Condor manually by typing as root `condor_master`. If you would like Condor to start in boot up, you will have to make a script to make that happen.

# Pool status

You can check the pool status by calling `condor_status`. It will list the current pool resources, their operating systems, if they are running jobs and other information.

# Managing jobs

To know the current status of a job, you can run `condor_q` to get information about all jobs in queue. With this command you get to see running jobs, held jobs, idle jobs and others.

To remove a job from the queue use `condor_rm JOB_ID`, with JOB_ID being the id of the job you want to remove. This id can be found by running `condor_q`.

For more detailed information you can refer to [this page](http://research.cs.wisc.edu/htcondor/manual/v8.4/2_6Managing_Job.html).

# Submitting jobs

To submit a job in Condor you use `condor_submit SUBMIT_FORM`, with SUBMIT_FORM the submit form's name. You must write the absolute path to this form if you are not in the form's current directory.

For more detailed information you can refer to [this page](http://research.cs.wisc.edu/htcondor/manual/v8.4/2_5Submitting_Job.html).
