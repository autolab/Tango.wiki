# Introduction
This is a guide to setup a fully self-sufficient Tango deployment environment out-of-the-box using Docker. The suggested deployment pattern for Tango uses Nginx as a proxy and Supervisor as a process manager for Tango and all its dependencies. All requests to Nginx are rerouted to a Tango process. 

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

2. Create a `config.py` file from the given template.  
    ```sh
    $ cp config.template.py config.py
    ```

3. Install docker on host machine by following instructions on the [docker installation page](https://docs.docker.com/installation/). Ensure docker is running by doing a `docker ps`.

4. Run the following command to build the Tango deployment image. 

    ```sh
    $ docker build --tag="tango_deployment" .
    ```
5. Ensure the image was built by running `docker images`; `tango_deployment` should appear in the list of images.

6. Run the following command to access the image in a container with a bash shell. The `-p` flag will map `nginxPort` on the docker container to `localPort` on your local machine (or on the VM that docker is running in on the local machine) so that Tango is accessible from outside the docker container. 
    ```sh
    $ docker run --privileged -p <localPort>:<nginxPort> -it tango_deployment /bin/bash
    ```

7. Now, inside the container, edit `config.py` with Docker container specific options (`COURSELABS` path, `OUTPUT` path, `DOCKER_VOLUME_PATH`, etc...). Furthermore, ensure that `USE_REDIS = True`.

8. Run the following command to start supervisor, which will then start Tango and all its dependencies.

    ```sh
    $ service supervisor start
    ```

9. Run `curl localhost:<nginxPort>` to ensure everything was setup correctly and that Nginx is correctly routing requests. You should see a hello world message from Tango.

10. Follow [these directions](https://github.com/autolab/Tango/wiki/Set-up-Local-Docker-VMMS) to get started with setting up the localDocker VMMS for Tango within the Docker container. Note that this VMMS can be substituted for any other one on the list of supported VMMS's.

11. Test the setup using [the testing guide](https://github.com/autolab/Tango/wiki/Testing-Tango).