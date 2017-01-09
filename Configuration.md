Condor has an incredibly wide range of configuration possibilities, though you won't need to modify most of them. In this repository, in the [Configuration files folder](https://github.com/niclabs/HTCondorLabs/tree/master/Configuration%20files), you will find the files you need to run Condor on the lab computers.

# Placing files

The configuration files are local Condor configuration files. That means each machine in the pool have their own files. The local configuration files are to be placed in `/etc/condor/config.d`.

## File names

Condor reads every file that is placed in config.d in order and it will be overwriting previous files configurations. That means that if you have A=10 in file '00.config', and A=50 in file '20.config'. When Condor finish reading the files to start, A will have the value of 50, because '20.config' was read after '00.config'.

