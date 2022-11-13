## Docker 
Docker is open-source platform that provides the ability to package, ship and run an application anywhere in a loosely isolated environment.
## Container
Container is running instance of a docker image and it is lightweight and contain everything needed to run the application, so you do not need to rely on what is currently installed on the host. we can run a container by using a image.(Dockerfile > Docker image > Docker container.)

## Docker Image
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
|COPY		|Copy files and directories to the image |	|COPY resources/jdk-7u79-linux-x64.tar.gz /tmp/

                                                                 RUN tar -zxvf /tmp/jdk-7u79-linux-x64.tar.gz -C /usr/local

                                                                 RUN rm /tmp/jdk-7u79-linux-x64.tar.gz

|ADD		|Copy files and directories to the image |	Creates new layer; use is discouraged|
|RUN		|Execute command in image during build process |	Creates new layer|
|CMD		|Set default arguments for container start |	Only one entry per build stage|
|ENTRYPOINT	|Set default command for container start |	Only one entry per build stage|
|EXPOSE		|Define port assignments for running container |	Ports must be exposed when starting the container|
|VOLUME		|Include directory in the image as a volume when starting the container in the host system	| -|
