API Gatewaay 

AuthenticationAuthrization,Security,Fault Tolerence,serice aggregation . API Gateways gets executed before or after each request o provide common features to the microservices.

We use ZUUL,EUREKHA DISCOVERY dependencies to provide apigateway functionality and make it registered in eurekha serve .

@EnableZuulProxy : provide on top of main class
@EnableDIscoveryClient : Enables discovery of service in eurekha

To provide coomon features implement a class(annotate @Component) extending ZuulFilter class .
ZuulFilter has 4 methods 
shouldFilter() - Should filter be executed or not
run()- Actual logic i.e, logging/security etc
filterType()- When should filter shud execute i.e., pre,post,error
filterOrder() - sets priority of the filter if we have multiple filters 

To make request go through Zuul API URL of invoking a service shud be changed as like below

https:localhost:<port of zuul api>/<service-application-name>/URI 
Actual request will be without zuul
https:localhost:<port of specific service>/URI

Inorder to make a service to call another service we use Feign proxy with 
@FeignClient(name="target-service-name")
Instead of this name shud be changed to zuul-service-name and change url port to zuul service
and mapping should start from <target-service-name/URI> on method call of proxy i.e
@FeignClient(name="zuul-service-name) - on top of proxy
@GetMapping("/<target-servie-name>/URI")
pulic <return type> methodName{}
Full RUL is https:localhost:<port of zuul>/<target-service-name>/URI