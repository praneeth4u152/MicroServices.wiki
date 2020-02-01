This server mantains all the micro services that are running . If we want to communicate from one microservice to other we connect via Ribbon load balancer where Ribbon connects with Eurekha Naming server to get the target service .
We have to register all microservices in Eurekha Naming Server

For this we have to create a project for Eurekha Naming server, to create the same dependency required for this is 'Eurekha Server' , Config Client and Dev Tools to auto restart server and Actuator 

@EnableEurekhaServer : Enables Service as Eurekha Server if it is defined on top of main class

Inside application.properties we have to maintain below properties
spring.application.name= ....
server.port=....
eurekha.clint.register-with-eurekha=false //not to register this ervice itself with eurekhha
eurekha.client.fetch-registry=false

With this if we start server and access url (https://localhost:port/eurekha) then we will be able to see eurekha dashboard which shows services registered with it

To configure any service to Eurekha add below dependency
<spring-cloud-starter-eurekha>
@EnableDiscoveryClient: Add this on top of main class

In application.properties

eurekha.client.service-url.defaultzone=...//URL of eurekha server i.e. https://localhost:port/eurekha

With this configuration till now we will be able to load balance microservice from one service to other service communication.

Earlier We have prefixxed with annotation @Ribbonclient(name=...) in the proxy with name of microservice where we get the result .Now with introduction eurekha server in all services ribbon client now check in eurekha server to get one of the available microservice to call .