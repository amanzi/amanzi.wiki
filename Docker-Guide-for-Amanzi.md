# Docker Guide for Amanzi

## Users 

We provide recent builds of Amanzi in Docker images on DockerHub that you can use to run the tutorials, examples from the test suites and your own local problems.

### Getting started: check the version

To quickly test your local docker environment you can use 

    docker run -it --rm metsi/amanzi:latest amanzi --print_version

and you should see output like,

    Amanzi Version  1.1-dev_035db0174
    GIT branch      master
    GIT global hash 035db0174
    ERROR: No xml input file was specified. Use the command line option --xml_file to specify one.
    Amanzi::SIMULATION_DID_NOT_RUN

Docker will download the image from dockerhub.com if you don't have it stored locally already.

### Running the tutorial problem

There is a script to help you run local files (https://github.com/amanzi/amanzi/Docker/run-amanzi-docker), and have the output written to a local directory.  You can take this script and modify it to your needs, also we plan to improve the flexibility of the script over time.

Here we explain the options used in this script, and how this relates to the Amanzi image we created.  Specifically, to run with a local input file and to have output written locally we have to share a directory from the host system (your computer) and the container system (the running Amanzi image).  The options we use are:

    -v   mount_point_on_host:mount_point_on_container
    -w   sets current working directory on the container
    --rm deletes the container on exit

If we define a few environment variables the use of these options in the _docker run_ command should be fairly intuitive.  Specifically, we define,

    HOST_MNT=`pwd -P`
    CONT_MNT=/home/amanzi_usr/work
    CONT_PWD=/home/amanzi_usr/work

leads to a command like,

    docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/amanzi:latest amanzi --xml_file=<XML_INPUT_FILE>

To run in parallel with mpirun the command would be,

    docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/amanzi:latest mpirun -n 4 amanzi --xml_file=<XML_INPUT_FILE>

To use the script to run the tutorial problem, the script encapsulates most of the arguments,

    cd <path-to-amanzi-repo>/doc/tutorial/saturated
    ../../../Docker/run-amanzi-docker --xml_file=amanzi_steady_linear-isv2.xml

And you should see the output of the Amanzi run on your screen.  For more information about the tutorial problems, please refer to the User Guide.




## Developers

