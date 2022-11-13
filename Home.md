https://docs.docker.com/engine/reference/commandline
## Docker 
Docker is open-source platform that provides the ability to package, ship and run an application anywhere in a loosely isolated environment.
## Image
A Docker image is a file that contains set instructions. Docker images is used create docker container. Docker image is created by Dockerfile.

## Container
Container is running instance of a docker image and it is lightweight and contain everything needed to run the application, so you do not need to rely on what is currently installed on the host. we can run a container by using a image.(Dockerfile > Docker image > Docker container.)

## Dockerfile
Dockerfile is a recipe for creating an image. its contains set of instructions for an creating image. we creates image with the help  of { docker build -t <ImageName> . } command. When we run `docker run -it <ImageName>` command then its creates container.

Syntax for instruction :

 INSTRUCTION arguments


|Instruction|	Description	  |  Comment |
|---------- | --------------- |---------|
|FROM		|Set base image	Must appear as the first instruction | only one entry per build stage|
|ENV		|Set environment variables for build process and container runtime |	—|
|ARG		|Declare command line parameters for build process |	May appear before the FROM instruction|
|WORKDIR 	|	Change current directory	|-
|USER		|Change user and group membership	| -
|COPY		|Copy files and directories to the image from local 	| just copy  |
|ADD		|Copy files and directories to the image from local/URL | copy , unzip , and delete zip file |
|RUN		|Execute command in image during build process |	Creates new layer|
|CMD		|Set default arguments for container start |	Only one entry per build stage|
|ENTRYPOINT	|Set default command for container start |	Only one entry per build stage|
|EXPOSE		|Define port assignments for running container |	Ports must be exposed when starting the container|
|VOLUME		|Include directory in the image as a volume when starting the container in the host system	| -|

`From instruction` The FROM instruction sets the base image on which subsequent instructions operate. This instruction may only exist once per build stage and must appear as the first instruction. There is one caveat, the ARG instruction may appear before the FROM instruction. Each Docker image has exactly one base image.

 FROM image[:<tag>] [AS <name>] 



eg: FROM ubuntu


`ARG` The ARG instruction declares a variable in the Dockerfile that is only available during the build process. The value of a variable declared with ARG is passed as a command line argument when the build process is started. Here is an example in which we are declaring the “user” build variable.

ARG user

When we start the build process, we pass the actual value of the variable:

docker build --build-arg user=brijesh

When declaring the variable, you can choose to specify a default value. If a suitable argument is not passed when starting the build process, the variable is given the default value.

ARG user=tester

`ENV instruction` The ARG instruction declares a variable in the Dockerfile that is  available during the build and container run process.

ENV version="1.0"

`WORKDIR` The WORKDIR instruction is used to change directories during the build process.(The WORKDIR instruction is roughly equivalent to the cd command on the command line.)

`USER` The USER instruction is used to change the current (Linux) user.

`COPY and ADD instructions` The COPY instructions is used to copy files and directories from local to the Docker image. The ADD instruction behaves nearly identically, but it can retrieve URL resources and unpacks compressed files.


COPY source destination
Add source destination 

If you want to add a xx.tar.gz to a /usr/local in container, unzip it, and then remove the useless compressed package.

For COPY:

COPY resources/jdk-7u79-linux-x64.tar.gz /tmp/

RUN tar -zxvf /tmp/jdk-7u79-linux-x64.tar.gz -C /usr/local

RUN rm /tmp/jdk-7u79-linux-x64.tar.gz

For ADD:

ADD resources/jdk-7u79-linux-x64.tar.gz /usr/local/


`RUN instruction' Execute commands in during build process.

RUN echo "Hello $(whoami)"
RUN chmod 777 /usr/test.txt


`CMD and ENTRYPOINT instructions`  CMD and ENTRYPOINT instructions execute a command when the container is started. There is a little difference between the two instructions.
<Instruction> ["executable", "parameter no. 1", "parameter no. 2", ...]

A CMD command is used to set a default command that gets executed once you run the Docker Container. In case you provide a command with the Docker run command, the CMD arguments get ignored from the dockerfile

An ENTRYPOINT command, unlike CMD, does not ignore additional parameters that you specify in your Docker run command.






