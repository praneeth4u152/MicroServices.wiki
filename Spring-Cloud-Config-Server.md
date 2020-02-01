SpringCloudConfigServer helps us to manage a central configuration for different environments and this is mantained in GIT repository

Config client starter dependency is required to connect to springcloudconfig server inside restservice project

@ConfigurationProperties("limits-service") on top of pojo class
Class LimitsValues{
public String minVal;
public String maxVal;
........
}
@ConfigurationProperties: This class retrieves values from application.properties with annotation 
	
Spring Cloud Config Server
-------------------------- 
@EnableConfigServer : On top of main class, Enable springcloudconfig server

	Create a git repo and create properties files specific to each micro servvice and each environments and connect git repo to spring cloud project with application.properties

	Ex: limits-service.properties
		limits-service-qa.peroperties
		limits-servie-prod.properties 
	limits-service is the application name of the rest service.(http:/localhost:888/limits-service/qa)
	
	Inside application.properties file create entry to connect git repo
	spring.config.server.git.uri =file:///xxxxxxxxx .
	spring.application.name = xxxx
	server.port=yyyy

Spring Cloud config Client
--------------------------
Change application.prperties to bootstrap.properties in client server ex: limits-service rest service
include property
	spring.cloud.config.server = http://localhost:8888/
	spring.active.profile=dev or qa or prod
