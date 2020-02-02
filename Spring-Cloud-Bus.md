Auto refresh of the multiple microservices when there is change done on the service in GIT repository.
We can use KAfka,rabbitmq to use cloud bus to refresh services .

Before this we have to start rabbitmq in background.
Add dependency <spring-cloud-starter-bus-amqp> to spring cloud config server project as this is the project which connects with GIT and all services where it needs to be implemented .

Once after launching all services we need to hit https:localhost:port/bus/refresh to refresh all configuration changes to the services  so that latest changes will b picked from git by spring cloud server