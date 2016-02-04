# Introduction
This is a guide to setup a fully self-sufficient Tango deployment environment out-of-the-box using Docker. The suggested deployment pattern for Tango uses Nginx as a proxy and Supervisor as a process manager for Tango and its dependencies. All requests to Nginx are rerouted to a Tango process. 

## Details
* Nginx default port - 8600
* Tango ports - 8610, 8611
* Redis port - 6379
* You can change any of these in the respective config files in `deployment/config/` before you build the `tango_deployment` image.

## Steps

1. Clone the Tango repo

    ```sh
    $ git clone https://github.com/autolab/Tango.git; cd Tango
    ```
2. Create a `config.py` file from the given template. Ensure that `USE_REDIS = True`.
    ```sh
    $ cp config.template.py config.py
    ```

3. Install docker on host machine by following instructions on the [docker installation page](https://docs.docker.com/installation/). Ensure docker is running by doing a `docker ps`.

4. Run the following command to build the Tango deployment image. If you see `ERROR` during the supervisor start command, ignore it; the process needs to be started manually.  

    ```sh
    $ docker build --tag="tango_deployment" .
    ```
5. Ensure the image was built by running `docker images`; `tango_deployment` should appear in the list of images.

6. Run the following command to run the image in a container with a bash shell.
    ```sh
    $ docker run --privileged -it tango_deployment /bin/bash
    ```
7. Now, inside the container running the image run the following series of commands. Again, ignore the `ERROR` during the `supervisor start` command.

    ```sh
    $ service supervisor start
    $ service nginx start
    $ docker daemon &
    ```
8. Edit the `COURSELABS` key in `config.py` to ensure that it makes sense given the context of the docker container. 
9. Run the following command to login to the supervisor shell to start all processes. All four processes (2 tangos, jobManager, and redis) should now be running.

    ```
    $ supervisorctl
    supervisor> start all
    supervisor> exit
    ```
10. Run `curl localhost:8600` to ensure everything was setup correctly and that nginx is correctly routing requests. You should see a hello world message from Tango.
11. Follow [these directions](https://github.com/autolab/Tango/wiki/Set-up-Local-Docker-VMMS) to get started with setting up the localDocker VMMS for Tango within the Docker container. Note that this VMMS can be substituted for any other one on the list of supported VMMS's.
12. Test the setup using [the testing guide](https://github.com/autolab/Tango/wiki/Testing-Tango).