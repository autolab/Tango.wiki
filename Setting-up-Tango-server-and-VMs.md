### Contents
* [Introduction] (#intro)
* [Setting up the Tango server] (#server)
* [Setting up Tango VMs] (#vm)
* [Using Tango locally] (#local)
* [Using Tango on Amazon EC2] (#ec2)
* [Running a sample job] (#test)

### <a name="intro"> Introduction </a>

Tango is a job dispatching service with a REST API. More can be learned about the REST API [here](https://github.com/autolab/Tango/wiki/Tango-REST-API). The Tango service consists of two components: the Tango server and Tango VMs. The Tango server validates jobs, adds them to a job queue and spawns threads that manage that job. The jobs are run on Tango VMs. In order to run jobs on a cluster of machines, the following needs to be done:

1. The VMMS API must be implemented for that platform such as KVM, OpenStack, Xen, Docker etc. The VMMS API has been implemented to run jobs locally and on Amazon EC2 in `vmms/localSSH.py` and `vmms/ec2SSH.py`, respectively.

2. Machines on that platform must be bootstrapped so that the autodriver can run jobs on these machines. The same must be done in order to run jobs locally.

This document outlines the steps needed to set up the Tango service.

### <a name="server"> Setting up the Tango server </a>

1. Obtain the source code.

    ```sh
    git clone https://github.com/autolab/Tango.git
    ```

2. Create a `courselabs` directory and assign that path to `Config.COURSELABS` in `config.py`.

3. Create a directory to store VM images and assign that path to `Config.TASHI_IMAGE_PATH` in `config.py`.

4. Populate `Config.KEYS` in `config.py` with some keys that the client will need to know to send autograding jobs to Tango.

### <a name="vm"> Setting up Tango VMs </a>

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

### <a name="local"> Using Tango locally </a>

Ensure that the following files are importing `vmms.localSSH` -

* `Tango/tangod.py`
* `Tango/worker.py`
* `Tango/restful-tango/tangoREST.py`

### <a name="ec2"> Using Tango on Amazon EC2 </a>

To run Tango on Amazon EC2, Tango must have permission to create and delete EC2 instances and it must have reference to an image that represents the Tango VM.

1. Enter your AWS credentials in `/etc/boto.cfg`.

2. Create a new EC2 linux instance and repeat the steps to [set up a Tango VM] (#vm).

3. From the AWS console, right click on the instance and create an image.

4. Enter the AWS constants under part 4 of `Tango/config.py`
    * Set the `DEFAULT_AMI` value to be the ID of the newly created image.

### <a name="test"> Running a sample job with the Tango Command-Line Client</a>

1. Run the Tango server. The server is running at the port defined in `config.py`. The default port is 3000.

    ```sh
    $ cd Tango
    $ python restful-tango/server.py
    ```

2. Open a `courselab` on Tango.

    ```sh
    $ python clients/tango-rest.py -P <port> -k <key> -l <courselab>
    ```

4. Upload files necessary for the job.

    ```sh
    $ python clients/tango-rest.py -P <port> -k <key> -l <courselab> \
        --upload --filename <.../Tango/clients/job1/hello.sh>
    $ python clients/tango-rest.py -P <port> -k <key> -l <courselab> \
        --upload --filename <.../Tango/clients/job1/autograde-Makefile>
    ```

5. Add the job to the queue. Note: `localFile` is the name of the file that was uploaded and `destFile` is the name of the file that will be on the VM. One of the `destFile` attributes must be `Makefile`.

    ```sh
    $ python clients/tango-rest.py -P <port> -k <key> -l <courselab> \
        --addJob --infiles \
        '{"localFile" : "hello.sh", "destFile" : "hello.sh"}' \
        '{"localFile" : "autograde-Makefile", "destFile" : "Makefile"}' \
        --image <image.img> --outputFile <outputFileName> \
        --jobname <jobname> --maxsize <maxOutputSize> --timeout <jobTimeout> 
    ```

6. Get job output.

    ```sh
    $ python clients/tango-rest.py -P <port> -k <key> -l <courselab> \
        --poll --outputFile <outputFileName>
    ```

The output should look something like this:


    Autograder [Thu Jan  8 23:20:21 2015]: Received job tango_test:9
    Autograder [Thu Jan  8 23:20:23 2015]: Success: Autodriver returned normally
    Autograder [Thu Jan  8 23:20:23 2015]: Here is the output from the autograder:
    ---
    ...