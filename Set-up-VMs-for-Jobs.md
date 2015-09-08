### Introduction

Some VMMSs need the VM permissions to be set up manually before they can be used to process jobs. 

### Instructions

1. Compile the autodriver

    ```sh
    $ cd autodriver/
    $ make clean; make
    $ cp -p autodriver /usr/bin/autodriver
    ```
    
2. Create the `autograde` Linux user.
    ```sh
    $ useradd autograde
    ```

3. Create the autograde directory and change its owner and group to `autograde`

    ```sh
    $ mkdir autograde
    $ chown autograde autograde
    $ chown :autograde autograde
    ```
