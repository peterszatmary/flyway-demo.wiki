# Freemarker with SpringBoot

[Freemarker](http://freemarker.org/) is java templating engine. This article is about how to easily use it with Springboot. 

## Pom.xml dependency

```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-freemarker</artifactId>
</dependency>
```

## hello.ftl

```html
<!DOCTYPE html>
<html lang="en">
<body>
    <h1>Application in ${environment} mode</h1>
    <strong>Date:</strong> ${time?date}
    <br>
    <strong>Time:</strong> ${time?time}
    <br>
    <strong>Message:</strong> ${message}

    <h1>Persons</h1>
    <#list persons as person>
        <ul>
          <li>${person.id} - ${person.name}</li>
        </ul>
    </#list>
</body>
</html>
```

## HelloControler.java


```java
@Controller
public class HelloController {

    @Value("${application.message}")
    private String message;

    @Autowired
    private Environment env;

    @Autowired
    private PersonRepository personRepository;

    @GetMapping("/")
    public String welcome(Map<String, Object> model) {
        model.put("time", new Date());
        model.put("message", this.message);
        model.put("persons", personRepository.findAll());
        model.put("environment", env.getProperty("environment"));
        return "hello";
    }
}
```