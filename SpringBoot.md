# SpringBoot- 
that provides the RAD (Rapid Application Development) with very less configuration and have web server embadded with it. so no need to deploy war file on the server.
            easy intergrated with database layed with the helo of JPA.spring-boot-starter-web module to start and run the application quickly.
			
			Spring Boot Framework is widely used to develop REST APIs and web application.The primary feature of Spring Boot is Autoconfiguration. and It reduces boilerplate code.
			by using annotation.
			it has concept of starter in pom.xml that internally takes care of downloading the dependencies JARs based on Spring Boot Requirement.
			
			
			
Limitations of Spring Boot
Spring Boot can use dependencies that are not going to be used in the application. These dependencies increase the size of the application.

SpringApplication:The SpringApplication is a class that provides a convenient way to bootstrap a Spring application. It can be started from the main method. We can call the application just by calling a static run() method.

SpringApplication.run(ClassName.class, args)

Properties Files: its used to store configuration relatd data like server-port etc. spring boot also support YAML(hierarchical configuration).

latest version is 3




Spring Initializr :- Web application that provides the service to create springboot project setup(project type- maven,gradle -Springboot verison, project package and artifact, PAckaing-.jar or .war,java version, dependencies)
