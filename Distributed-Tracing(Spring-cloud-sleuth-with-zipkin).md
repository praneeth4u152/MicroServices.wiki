

spring-cloud-sleuth
-------------------

Add dependency of <spring-cloud-sleuth> to all services we want to trace the request .
For each request a specific ID is assigned across multiple servicess so that each request can be tracked in case of issue, but this logs are distributed in each service which is not centralized at this moment

To enable sleuth along with dependency add below Bean in main class
public AlwaysSampler defaultSampler(){return new AlwaysSample();}

Zipkin Distributed Tracing Server
---------------------------------
Zipkin is used to trace centralized logs. To send logs to zipkin we use RabbitMQ . Install RabbitMQ and also download zipkin server and start zipking server with rabbit mq up and running .make zipkin to listen to rabbitmq to log any logs . All logs of each service are sent to rabbitmq and rabbitmq sends it to zipkin , in zzipkin we have a web page to track each request and service logs

Install RabbitMQ and Zipking Tracing server on the server where microservices are running, zipkin tracing server is a jar
To start zipkin server
Zipkin server is launched as a jar from command line
cmd>SET RABBITURI=amqp://localhost java -jar zipkin-server-2.3.3.jar

Connecting Micro Services to Zipkin VIA RabbitMQ
------------------------------------------------
Add dependency <spring-cloud-starter-sleuth> and <spring-cloud-sleuth-zipkin> and <spring-cloud-starter-bus-amqp>
to make all services to send logs to mq
Once these dependecy are added then spring sends messages compatible to mq and zipkin

https://dzone.com/articles/spring-cloud-amp-spring-bootimplementing-zipkin-se

Also create a project for Zipkin server and connect the project to eurekha server and run zipkin as a microservice . Inorder to enable zipkin to spring boot project add below dependencies
<dependency>
    <groupId>io.zipkin.java</groupId>
    <artifactId>zipkin-server</artifactId>
    <version>2.11.7</version>
</dependency>
<dependency>
    <groupId>io.zipkin.java</groupId>
    <artifactId>zipkin-autoconfigure-ui</artifactId>
    <version>2.11.7</version>
</dependency>

Also add <spring-cloud-sleuth-zipkin> to eurekha server
@EnableZipkinServer : enables service as zipkin server
@EnableDiscoveryClient : Makes zipkin server visible to eurekha server