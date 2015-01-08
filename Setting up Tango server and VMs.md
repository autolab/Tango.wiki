### Contents
* <a href="#intro"> Introduction </a>
* <a href="#server"> Setting up the Tango server </a>
* <a href="#vm"> Setting up Tango VMs </a>
* <a href="#local"> Using Tango locally </a>
* <a href="#ec2"> Using Tango on Amazon EC2 </a>
* <a href="test"> Running a sample job </a>

### <div id="intro"> Introduction </div>

Tango is a job dispatching service with a REST API. More can be learned about the REST API [here](https://github.com/autolab/Tango/wiki/Tango-REST-API). In order to allow jobs to be run on a cluster of machines, two things must be achieved:

1. The VMMS API must be implemented for that platform such as KVM, OpenStack, Xen, Docker etc. The VMMS API has been implemented to run jobs locally and on Amazon EC2 in `vmms/localSSH.py` and `vmms/ec2SSH.py`, respectively.
2. Machines on that platform must be bootstrapped so that the autodriver can run jobs on these machines. The same must be done in order to run jobs locally.

This document outlines the steps taken to set up the Tango service.

### <a id="server"> Setting up the Tango server </a>

1. Obtain the source code.

    ```sh
    git clone https://github.com/autolab/Tango.git
    ```

2. Create a `courselabs` directory and assign that path to `Config.COURSELABS` in `config.py`.

3. Run the Tango server

    ```sh
    cd Tango
    make startTango
    ```

### <a id="vm"> Setting up Tango VMs </a>

A Tango VM must have the autodriver binary installed and have the `autograde` user created, so that the autodriver can run a job and produce the output, as expected. Currently, Tango VMs have to be Linux machines. Here are the instructions to the bootstrap process. 

1. Compile the autodriver

    ```sh
    cd autodriver/
    make clean; make
    cp autodriver /usr/bin/autodriver
    ```
    
2. Create the `autograde` Linux user.
    ```sh
    useradd autograde
    ```

3. Create the autograde directory and change its owner and group to `autograde`

    ```sh
    mkdir autograde
    chown autograde autograde
    chown :autograde autograde
    ```

### <a id="local"> Using Tango locally </a>

Ensure that the following files are importing `vmms.localSSH` -

* `Tango/tangod.py`
* `Tango/worker.py`
* `Tango/restful-tango/tangoREST.py`

### <a id="ec2"> Using Tango on Amazon EC2 </a>

2. Place your AWS boto config file in `/etc/boto.cfg`

    * Enter the AWS EC2 constants under part 4.

6. From the AWS console, right click on the instance and create an image.

In `config.py`, set the `DEFAULT_AMI` value to be the ID of the newly created image.

### <a id="test"> Running a sample job </a>