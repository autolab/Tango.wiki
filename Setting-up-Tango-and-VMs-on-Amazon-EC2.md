### Introduction

This page documents the steps taken to set up the Tango service on AWS. There are two components: (1) setting up the Tango server, and (2) creating an image that can run the autodriver. By the end of this set up, it should be possible to use the Tango client to run the test jobs (job1 to job7) on the Tango service.


### Setting up the Tango server

To set up a Tango server from a vanilla EC2 instance running Ubuntu 12.04, install git, gcc, make, Thrift dependencies and Thrift.


```
sudo apt-get update
sudo apt-get install git gcc make
sudo apt-get install libboost-dev libboost-test-dev libboost-program-options-dev libevent-dev automake libtool flex bison pkg-config g++ libssl-dev # install dependencies for the Apache Thrift compiler
wget http://www.trieuvan.com/apache/thrift/0.9.1/thrift-0.9.1.tar.gz # download the Thrift binaries
sudo tar -xvzf thrift-0.9.1.tar.gz
cd thrift-0.9.1
sudo ./configure
sudo make
sudo make install
thrift -version # prints Thrift version upon successful installation
# Remove all Thrift binaries after successfully installing Thrift (optional)
git clone https://github.com/autolab/tango3.git # From home directory
cd tango3 && sudo cp boto.cfg /etc/boto.cfg
```

Following this, start the tango server by running `./tangod.py`.

### Configuring an AMI for the autodriver

When an EC2 instance is created, it installs an image on that instance. This image can be one of the default Ubuntu, RHEL or Windows image, or a user-customised image, namely Amazon Machine Image (AMI). In the case of Tango, every instance created must run Ubuntu, have the autodriver installed with the right permissions and have the `autograde` user configured, so that the autodriver can run the job and produce the output, as expected. Here are the instructions to setting up this image.

* Create a t1.micro instance and choose the Ubuntu 64-bit AMI from the AWS console.
* Copy all contents from the autodriver directory in the tango3 repository onto the newly created instance.
* Install `make` and `gcc`.
* On the newly created EC2 instance, go into the autodriver directory and run `make clean && make`
* Copy the binary into the `bin`: `cp autodriver /usr/bin/autodriver`
* Update the following files by referring to an existing VM running a `rhel.img`:
* Create a key for user `autograde` in `/etc/passwd` [(more info)](http://www.cyberciti.biz/faq/understanding-etcpasswd-file-format/)
* Assign a group ID for user `autograde` in `/etc/group` [(more info)](http://www.cyberciti.biz/faq/understanding-etcshadow-file/)
* Include log in credentials for user `autograde` in `/etc/shadow` [(more info)](http://www.cyberciti.biz/faq/understanding-etcgroup-file/)
* Create `/home/autograde` and change its owner and group to autograde

`chown autograde autograde`

`chown :autograde autograde`

* From the AWS console, right click on the instance and create an image.

In `tango3/config.py`, set the `DEFAULT_AMI` value to be the ID of the newly created image.

### Running the jobs

Jobs can be sent to the Tango server from the Tango client as follows:

`./tango.py --addjob --jobname job3 --makefile autograde-Makefile --infiles bits.c datalab-handout.tar`