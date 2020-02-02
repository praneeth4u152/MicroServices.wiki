

spring-cloud-sleuth
-------------------

Add dependency of <spring-cloud-sleuth> to all services we want to trace the request .
For each request a specific ID is assigned across multiple servicess so that each request can be tracked in case of issue, but this logs are distributed in each service which is not centralized at this moment

To enable sleuth along with dependency add below Bean in main class
public AlwaysSampler defaultSampler(){return new AlwaysSample();}

Zipkin Distributed Tracing Server
---------------------------------
To enable 