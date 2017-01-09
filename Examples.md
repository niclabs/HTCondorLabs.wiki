Let's make a simple job example to get an idea of how to use Condor.

## Simple example

Let the following C program. It sleeps for a number of seconds and then duplicates the input. In the process it writes to the standard output.
```c
#include <stdio.h>

main(int argc, char **argv) {
    int sleep_time;
    int input;

    if (argc != 3) {
        printf("Usage: simple <sleep-time> <integer>\n");
        return 1;
    }
    sleep_time = atoi(argv[1]);
    input      = atoi(argv[2]);

    printf("Thinking really hard for %d seconds...\n", sleep_time);
    sleep(sleep_time);
    printf("We calculated: %d\n", input * 2);
    return 0;
}
```
Let's call this program `simple.c`. Then let's make the Condor submission form calling it 'example_submit.job' (the extension does not matter).
```
Universe   = vanilla
Executable = simple
Arguments  = 5 $(Process)
Log        = output/simple_$(Process).log
Output     = output/simple_$(Process).out
Error      = output/simple_$(Process).error
Queue 20
```
Breaking it down:
* universe: the type of job that is being send. Almost always you will be sending `vanilla` jobs.
* executable: the file that is going to be executed. You can send shell scripts here.
* arguments: the arguments the executable is going to receive.
* log: name of the job's log. It's really useful when diagnosing errors.
* output: the standard output data. (`stdout`)
* error: the standard error data. (`stderr`)
* `$(Process)`: numerical value that takes the value of the current process number.
* queue: 'add this job to the queue'. If a value is added it adds 20 different jobs, and each one will receive a different `$(Process)` number.

Create a folder in your current directory called 'output' and compile out C program as: `gcc -o simple simple.c`. Then open a console, go to your current directory and with Condor running type: `condor_q`. No jobs should be listed. Then submit our job template by typing: `condor_submit example_submit.job`. Try `condor_q` again and 20 jobs should display. As they start to finish the log, output and error files should start to be available. When all jobs finish, go to the 'output' folder. You can check some files to see how they work.

# Examples in repo

The example files that are in the repository are a bit more complex than the one last one. But the idea is the same, make your executable and then a submit form that specifies some things.

For all files in [Examples folder](https://github.com/niclabs/HTCondorLabs/tree/master/Examples) there are comments explaining what are each variable for, but there are a few ones that are quite important to note here.

* `transfer_input_files`: In this variable, you list all files you would like to transfer with your executable. For example if the executable needs to read from a file, you have to list that file here. Files are listed separating them with a coma (',').
* `transfer_output_files`: Files you would like to transfer back to the submit machine. All files that are created in the same directory of the executable are automatically transferred back. But that's not the case for files created in a folder or other directory. If you would like to transfer some of that files, you have to list them here (it may be a folder).
* `should_transfer_files`: Tells condor if files should be transferred to the executing machine. There are 3 options here: 
  * `YES`: Condor will automatically transfer the executable and all files listed as `transfer_input_files` to the executing machine.
  * `IF_NEEDED`: Condor can work with a file sharing system so as to not transfer every single file. This variable works as YES if there is no file sharing system.
  * `NO`: File transferring is disabled.
* `when_to_transfer_output`: Tells Condor when to transfer the output files back to the submit machine. There are 2 options:
  * `ON_EXIT`: when the executable exits on its own normally. When the job finishes.
  * `ON_EXIT_OR_EVICT`: when the executable exits, normally or is evicted from a machine. If everything goes well it is the same as `ON_EXIT`, however, if, and each time the job is evicted from a machine, files are transferred back to submit machine.

For more information refer to [this page](http://research.cs.wisc.edu/htcondor/manual/v7.6/2_5Submitting_Job.html).

## For more examples
For more specific documentation about the submission options in Condor refer to Condor's official [user manual](http://research.cs.wisc.edu/htcondor/manual/v8.4/2_Users_Manual.html).