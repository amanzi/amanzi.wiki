# Docker Guide for Amanzi

## Users 

We provide recent builds of Amanzi in Docker images on DockerHub that you can use to run the tutorials, examples from the test suites and your own local problems.

### Getting started: check the version

To quickly test your local docker environment you can use 

    docker run -it --rm metsi/amanzi:master-latest amanzi --print_version

and you should see output like,

    Amanzi Version  1.6-dev_16cf126e0
    GIT branch      master
    GIT global hash 16cf126e0
    ERROR: No xml input file was specified. Use the command line option --xml_file to specify one.
    Amanzi::SIMULATION_DID_NOT_RUN

Docker will download the image from dockerhub.com if you don't have it stored locally already.


### Getting the Amanzi demos source

To obtain the Amanzi demos we recommend using git,
    
    cd <YOUR_PATH_TO_CODES>
    git clone https://github.com/amanzi/amanzi.git amanzi-latest
    cd amanzi-latest
    git checkout master

This will clone the amanzi repository, and checkout the release branch (master).

### Running a demo problem

There is a script to help you run local files (https://github.com/amanzi/amanzi/blob/master/Docker/run-amanzi-docker), and have the output written to a local directory. You can download this script to your amanzi-1.5 directory and modify it to your needs, also we plan to improve the flexibility of the script over time.
Here we explain the options used in this script, and how this relates to the Amanzi image we created. Specifically, to run with a local input file and to have output written locally we have to share a directory from the host system (your computer) and the container system (the running Amanzi image). The options we use are:

    -v   mount_point_on_host:mount_point_on_container
    -w   sets current working directory on the container
    --rm deletes the container on exit

If we define a few environment variables the use of these options in the _docker run_ command should be fairly intuitive.  Specifically, we define,

    HOST_MNT=`pwd -P`
    CONT_MNT=/home/amanzi_usr/work
    CONT_PWD=/home/amanzi_usr/work

leads to a command like,
```
docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/amanzi:master-latest amanzi --xml_file=<XML_INPUT_FILE>
```
To run in parallel with mpirun the command would be,
```
docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/amanzi:master-latest mpirun -n 4 amanzi --xml_file=<XML_INPUT_FILE>
```
To use the script to run the tutorial problem, the script encapsulates most of the arguments,

    ## Move to the test location
    cd <path-to-amanzi-repo>/doc/tutorial/saturated

    ## Modify your script as follows
    # to add the xml file name
    HOST_MNT=`pwd -P`
    CONT_MNT=/home/amanzi_usr/work
    CONT_PWD=/home/amanzi_usr/work

    docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/amanzi:master-latest amanzi --xml_file=amanzi_steady_linear-isv2.xml

    ## Run your script
    sh ../../../Docker/run-amanzi-docker

And you should see the output of the Amanzi run on your screen.  For more information about the tutorial problems, please refer to the User Guide.


## Developers

### Debugging with the latest Continuous Integration (CI) image

A common challenge for developers is ensuring all the tests are passing, particularly in the CI build.  To help developers with this task we push the latest image from the CI build/test on each branch to docker hub.  The naming convention is straightforward,

     metsi/amanzi:<branch_name>-latest

with the one caveat that the <branch_name> has any "/" converted to "--", since the "/" character is not allowed in Docker image tags.

To start a container with an interactive shell to debug a failing test, use _docker run_.  For example, if the problem is on the master branch,

     docker run -it --rm --pull=always metsi/amanzi:master-latest /bin/bash

Here the "-it" option gives you an interactive session with a tty, and the pull=always ensures that you pull the latest container from docker hub.

### Actual debugging inside the container.

Sometimes just running the tests isn't enough.  The container is kept very minimalistic for the sake of faster downloads.  To get gdb or other tools inside the container, one must attach to a root shell within the container (sudo is not an option).  Start the container as above:

    docker run -it --rm --pull=always metsi/amanzi:master-latest /bin/bash

Then, open a second terminal, and find the container you just started on your primary terminal:

    docker container ls -a

Given the container ID, attach a root terminal on your secondary terminal:

    docker exec -it -u root <CONTAINER_ID> /bin/bash

Or, if you're only running one container for master-latest,

    docker exec -it -u root `docker container ls -a | grep master-latest | cut -d' ' -f 1` /bin/bash

In the secondary terminal, one can apt-get install gdb or similar, and then use it in the primary container command prompt.

