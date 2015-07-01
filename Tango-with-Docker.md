### Contents
* [Introduction] (#intro)
* [Local Docker] (#local)
* [Distributed Docker] (#dist)
* [Setting up your environment] (#setup)
* [Run a sample job] (#sample)

### <a name="intro"> Introduction </a>

This is a guide to set up Tango to run jobs in Docker containers, as opposed to Virtual Machines. If you have yet to set up Tango itself, please see the guide on [Setting up Tango server and VMs](https://github.com/autolab/Tango/wiki/Setting-up-Tango-server-and-VMs) first. There are two versions of Tango with Docker: Local and Distributed. The local version will allow Tango to run jobs in docker containers on Tango's host machine. The distributed version will allow Tango to run jobs in docker containers from a list of machines that can be accessed over SSH.

### <a name="local"> Local Docker </a>

1. Install docker on host machine by following instructions on the [docker installation page](https://docs.docker.com/installation/). Ensure docker is running by doing a `docker ps`.

2. Clone the Tango repository and go to Tango root directory.

    ```sh
    git clone https://github.com/autolab/Tango.git; cd Tango
    ```

3. Build base autograding Docker image from root Tango directory.

    ```sh
    docker build -t autograding_image vmms/
    docker images autograding_image    # Check if image built successfully and is ready to use
    ```

4. Copy `config.template.py` to `config.py`.

5. Update `VMMS_NAME` in `config.py`.

    ```python
    VMMS_NAME = "localDocker"
    ```

### <a name="dist"> Distributed Docker </a>

This feature is coming July 2015.

### <a name="setup"> Setting up your environment </a>

From the Tango directory:

```sh
sudo apt-get install python-pip
pip install virtualenv
virtualenv .
source bin/activate
pip install -r requirements.txt
mkdir volumes
```

### <a name="sample"> Run a sample job </a>

Before running Tango, activate `virtualenv`.

```sh
cd /path/to/Tango
source bin/activate
```

Then, start the Tango server.

```sh
python restful-tango/server.py
```

From another window, use the command-line client to send any of the jobs in the `Tango/clients/` directory. Ensure that `virtualenv` has been activated. Here's an example.

```sh
python clients/tango-rest.py -P 3000 -k test -l docker_test --runJob clients/job1/ --image autograding_image
```

When finished with your Tango session:
* Kill the Tango server. Python catches Ctrl-C, so you'll need to use `Ctrl-Z` followed by `kill %1` instead.
* Deactivate `virtualenv` on the command-line:

```sh
deactivate
```
