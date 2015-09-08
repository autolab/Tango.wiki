### Introduction

This is a guide to set up Tango to run jobs in a local Docker container. If you have yet to set up Tango itself, please see the guide on [Setting up Tango](https://github.com/autolab/Tango/wiki/Setting-up-Tango) first.

### Instructions

1. Install docker on host machine by following instructions on the [docker installation page](https://docs.docker.com/installation/). Ensure docker is running by doing a `docker ps`.

2. Go to Tango root directory.

    ```sh
    $ cd Tango
    ```

3. Build base Docker image from root Tango directory.

    ```sh
    $ docker build -t autograding_image vmms/
    $ docker images autograding_image    # Check if image built successfully and is ready to use
    ```

4. Update `VMMS_NAME` in `config.py`.

    ```python
    VMMS_NAME = "localDocker"
    ```