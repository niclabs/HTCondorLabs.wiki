The Condor GUI present in this repository let the user monitor the whole pool resources and manage jobs without any commands.

# Usage

To start the GUI just click on the 'condor_gui.py' file. 

## Main window

Once running in the top section you see the output of `condor_status` command.This is the whole pool status, what machines are busy, their operating system and since when they have been doing what they are doing now.

In the inferior section is the output of the `condor_q` command. It tells all submitted job's current status. You can see what jobs are running, what jobs are waiting to run and what jobs have been stopped or suspended. You can also remove a job from the queue by typing its ID in the box next to 'remove job' button.

Commands displayed in this window are updated every 5 seconds.

### Job submission

For submitting jobs via the condor GUI, click on the 'Submit Job' button and select the form you want to submit. This is the same as typing from console `condor_submit job_template_name`.

## Job submit form creation

You can create job templates by going to File and New Job (Ctrl+J). In this window you can select the executable, input files, input arguments and other options to be listed in the submission form, create job file by clicking the '...' button in the 'job file' box, and select a name. Then 'Create Job File' to see a preview of the contents of the submission form. Finally 'Save Job File' to save the file. After this you can submit it to Condor.

You can use this window to create your job files or modify the forms in [Examples](https://github.com/niclabs/HTCondorLabs/tree/master/Examples). 

### Recommendations

For a far better visual experience install [QDarkStyleSheet](https://github.com/ColinDuquesnoy/QDarkStyleSheet).