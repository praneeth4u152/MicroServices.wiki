https://howtodoinjava.com/spring-cloud/spring-hystrix-circuit-breaker-tutorial/

Spring Cloud Netflix Hystrix : It is used to implement Circuit Breaker network pattern . If there is a failed call to any microservice then this opens a circuit and calls a fallback method produce a valid output to the user instead of calling connected dependent  services 

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-hystrix</artifactId>
</dependency>

Inorder to open Hystrix able to scan only classes annotated with @Component and @Service .

@Service
public class GreetingService {
    @HystrixCommand(fallbackMethod = "defaultGreeting")
    public String getGreeting(String username) {
        return new RestTemplate()
          .getForObject("http://localhost:9090/greeting/{username}", 
          String.class, username);
    }
  
    private String defaultGreeting(String username) {
        return "Hello User!";
    }
}
Consumer application 
@SpringBootApplication
@EnableHystrixDashboard
@EnableCircuitBreaker
public class RestConsumerApplication {
    public static void main(String[] args) {
        SpringApplication.run(RestConsumerApplication.class, args);
    }
}
******************************
public interface GreetingClient extends GreetingController {
    @FeignClient(
  name = "rest-producer"
  url = "http://localhost:9090", 
  fallback = GreetingClient.GreetingClientFallback.class
)
    @Component
    public static class GreetingClientFallback implements GreetingController {
  
        @Override
        public String greeting(@PathVariable("username") String username) {
            return "Hello User!";
        }
    }
}
@Controller
public class GreetingController {
    @Autowired
    private GreetingClient greetingClient;
  
    @GetMapping("/get-greeting/{username}")
    public String getGreeting(Model model, @PathVariable("username") String username) {
        model.addAttribute("greeting", greetingClient.greeting(username));
        return "greeting-view";
    }
}

Hystrix dashboad can be viewed  http://localhost:9098/hystrix.stream