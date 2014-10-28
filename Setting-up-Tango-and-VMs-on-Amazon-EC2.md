### Introduction

Tango is a job dispatching service with a REST API. More can be learned about the REST API [here](https://github.com/autolab/Tango/wiki/Tango-REST-API). In order to allow jobs to be run on a cluster of machines, two things must be achieved:

1. The VMMS API must be implemented for that platform such as KVM, OpenStack, Xen, Docker etc. The VMMS API has been implemented for EC2.
2. Machines on that platform must be bootstrapped so that the autodriver can run jobs on these machines.

This document outlines the steps taken to set up the Tango service on AWS. By the end of this set up, it should be possible to use the Tango client to run the test jobs (job1 to job7) on the Tango service.


### Setting up the Tango server

1. Obtain the source code.

    ```sh
    git clone https://github.com/autolab/Tango.git
    ```

2. Place your AWS boto config file in `/etc/boto.cfg`

3. Specify the configurations.

    * Enter the AWS EC2 constants under part 4.

    * Create a `courselabs` directory and assign that path to `Config.COURSELABS`.
4. Run the Tango server

    ```sh
    cd Tango
    make startTango
    ```

### Bootstrapping an Autograding VM

In the case of Tango, every autograding VM must have the autodriver binary installed and have the `autograde` user created, so that the Tango can invoke the autodriver to run the job and produce the output, as expected. Here are the instructions to the bootstrap process.

1. Create a t1.micro instance and choose the Ubuntu 64-bit AMI from the AWS console.

2. Copy all contents from the `Tango/autodriver/` directory to the newly created instance.
3. On the newly created EC2 instance, compile the autodriver

    ```sh
    cd autodriver/
    make clean; make
    cp autodriver /usr/bin/autodriver
    ```
    
4. Create the `autograde` Linux user.
5. Create the autograde directory and change its owner and group to `autograde`

    ```sh
    mkdir /home/autograde
    chown autograde autograde
    chown :autograde autograde
    ```

6. From the AWS console, right click on the instance and create an image.

In `config.py`, set the `DEFAULT_AMI` value to be the ID of the newly created image.

### Running the jobs

Jobs can be sent to the Tango server from the Tango client as follows:

`./tango.py --addjob --jobname job3 --makefile autograde-Makefile --infiles bits.c datalab-handout.tar`