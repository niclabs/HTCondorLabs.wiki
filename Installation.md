The first thing you need to do to install Condor is define the version you will be using. In this wiki and all tests made in the lab, Condor 8.4.10 was used.

# Downloading

Go to [this page](http://research.cs.wisc.edu/htcondor/instructions/) and select the stable link of your operating system. Follow the instructions there. In case your operating system's repository recommends a "newer" (older) version of Condor, you will have to select the one that corresponds to Condor's official repository.

### Fedora

In Fedora (22 or newer) use the following commando to display Condor available versions: `dnf --showduplicates list condor`. Then install the version you want, for 8.4.10 type: `dnf install condor-8.4.10-1.el7`. If some option prompts, select personal Condor, as we will be using the configuration files in this repository.

### Ubuntu

In Ubuntu use the following command to display Condor available versions: `apt-cache policy condor`. And then `apt-get install condor=8.4.10-390598-ubuntu14` (just the name displayed in the list).
Ubuntu will try to update Condor to Condor 8.5.8, that is a relatively new release but I would recommend keeping the same version release on all machines in your pool.

# Check installation

You should now have Condor installed with a personal configuration! 

Condor creates a 'condor' user for running jobs. Check that the user was added by typing `tail /etc/passwd | grep condor`.
Condor configuration files should be in `/etc/condor`. There should be a file called 'condor_config', a folder called 'config.d' and other things. 'condor_config' have all universal configurations of Condor. You should not modify this file because it may be replaced by other one in an update. 'config.d' is the local configuration file folder, every local configuration should be made here. Follow the [Configuration](https://github.com/niclabs/HTCondorLabs/wiki/Configuration) section in this wiki to learn more.

## Few tests

To complete the installation let's check Condor was correctly installed.
In console type `pstree | grep condor`. If nothing is displayed, as root, type `condor_master` and try again. Try `condor_status` and `condor_q` to check Condor's pool status and queue. Both should be displaying some information, if not, type as root `condor_restart` and try again.
`condor_status` should display the slots available in your machine, that is the number if processors your machine has, the operating system and other information. `condor_q` displays the job queue's current status, it should be empty as we have yet to submit anything.

If all worked out, you now have Condor correctly installed on the machine.