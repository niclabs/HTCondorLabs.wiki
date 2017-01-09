Condor has an incredibly wide range of configuration possibilities, though you won't need to modify most of them. In this repository, in the [Configuration files folder](https://github.com/niclabs/HTCondorLabs/tree/master/Configuration%20files), you will find the files you need to run Condor on the lab computers.

# Placing files

The configuration files are local Condor configuration files. That means each machine in the pool have their own files. The local configuration files are to be placed in `/etc/condor/config.d`.

## File names

Condor reads every file that is placed in config.d in order and it will be overwriting previous files configurations. That means that if you have A=10 in file '00.config', and A=50 in file '20.config'. When Condor finish reading the files to start, A will have the value of 50, because '20.config' was read after '00.config'.

# Files

In this section we will describe what is the utility of each file in the Configuration files folder.

### 00*.config

The '00personal_condor.config' file list the necessary configuration for a **single machine pool**. That is, a pool with a single computer, and that computer is also the host of the whole pool.
The description of each option is listed in the file.

If you want a sole machine Condor pool, for testing or whatever, just put this file in `/etc/condor/config.d` folder overwriting a previous one if already present.

### 40*.config

The '40\*.config' files are the ones needed to add machines into Condor's pool, **assuming you have the firewall deactivated in all machines in the pool**. There are 2 files: '40root_master.config' and '40root_slave.config'. 
* The _master file is placed in only 1 computer, the host. That is, the computer that controls the whole pool, the one that defines where a job must be run. It is important that this file **must be updated every time a new machine is added to the pool**. The `ALLOW_WRITE` variable needs to have the IP (or name) of all machines in the pool, that is, for example, to let the jobs transfer back files after finishing.
* The _slave file is placed in all machines that are not the host one. This file is the same for all machines, and it is not needed to update it every time a new machine is added to the pool. That is because these machines are no connected between them, they are all connected to each other by the host machine. In this file write the host machine's IP (or name) in the `ALLOW_WRITE` variable, and that's it.

### 41*.config

The '41shared_port.config' file lists the required variables to let Condor use a sole port for all connection between machines. This allows more security in the pool, and easier to find where a problem is when something bad happens. This file let you set up your pool with multiple machines **with a firewall activated**. The only thing you need to do for this to work, is open port 9618 in your firewall, or open the port you want and modify the `SHARED_PORT_ARGS` variable in the configuration file.

Reminder: You have to open the port in all machines in your pool, and have the same port listed in `SHARED_PORT_ARGS` for all machines.

### Other configurations

Condor allow a lot of different configurations, so a file that lists all of them can be found by `condor_config_doc`. This file is for reference and you don't need to place it directly anywhere, although it is no harm to put it in `/etc/condor`. Most likely you won't need any of them, but in case you need them, refer to the official Condor [documentation page](http://research.cs.wisc.edu/htcondor/manual/v8.4/3_3Configuration.html), create a file in `/etc/condor/config.d` and add what you need. You also may add those configurations to any of the 3 existing files, but it is better to have different configurations in its own files.

# So what to place and where

Place all file in `/etc/condor/config.d`.

In the host machine:
* '00personal_condor.config'. Overwrite the existing file if present.
* '40root_master.config'. You will have to modify  the `ALLOW_WRITE` variable to fit your pool.
* '41shared_port.config'. Place as it is. Modify the port if you want to change it.

In slave machines:
* '00personal_condor.config'. Overwrite the existing file if present.
* '40root_slave.config'. You will have to modify  the `ALLOW_WRITE` variable to refer to your pool host machine.
* '41shared_port.config'. Place as it is. Modify the port if you want to change it.

**Note 1:** once a new machine is added to the pool, it will not appear immediately in `condor_status`. That is because Condor checks for new machines every 5 minutes, so you can wait, or accelerate the process by calling `condor_restart` in the host machine.

**Note 2:** if changes in the configuration files are done while Condor is running, you will have to reconfigure Condor for the changes to take place, for that use the following command: `condor_reconfig`.