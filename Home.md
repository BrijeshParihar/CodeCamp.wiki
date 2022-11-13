## Docker 
Docker is open-source platform that provides the ability to package, ship and run an application anywhere in a loosely isolated environment.
## Container
Container is running instance of a docker image and it is lightweight and contain everything needed to run the application, so you do not need to rely on what is currently installed on the host. we can run a container by using a image.(Dockerfile > Docker image > Docker container.)

## Dockerfile
Dockerfile is a recipe for creating an image. its contains set of instructions for an creating image.  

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



