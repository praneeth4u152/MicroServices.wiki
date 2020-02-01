It is Rest Service Client . A service can be called from another micro service in 2 ways 1)RestTemplate 2)Feign Client

To include Feign in the project Spring cloud has dependecy <spring-cloud-starter-feign>
@EnableFeignClients : include this anotation on top of spring boot main class to enable feign client for the particular service
@FeignClient("package to scan") : Write a proxy service i.e. interface to call another microservice where This class is considered as as consuming service and annotate it as FeignClient . Method inside this proxy is similar to method of consuming microservice method, you can call from service layer directly method inside this proxy Spring cloud takes care of consuming the service.


Add Feign Dependency to Project and ENable Feign Client and create a proxy and call the proxy to consume other sevice

With Feign define a simple proxy i.e., interface annoted as
@FeignClient(name="target-application-name",url="localhost:8000")
public interface FeignProxy{

	//Here write a requestmapping method GET/POST similar to method that is written in target service consuming
	@GetMapping("uri")
	public Bean get vale(@PathVariable("var1") var1,@PathVariable(var2) var2);
	
}

Then from controller/service call this proxy just like calling a interface rest is taken care and result is same as resttemplate
@RibbonClient(name="target-application-name") : We add this annotation to the proxy interface inorder to enableribbon to search the target services in eurekha naming server that is getting configured .
Also add dependency <spring-cloud-starter-ribbon>
Add Eurekha Discovery dependency when creating spring boot project to make it dicovere inside Eurekha server