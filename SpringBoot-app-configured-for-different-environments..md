# SpringBoot app configured for different environments

Here is configuration that with just one property change let you use application with specific environment database.

## DbConfig.java

```java
@Configuration
public class DbConfig {

    @Autowired
    private Environment env;

    // vagrant-mysql
    @Bean
    public DataSource dataSource() {
        BasicDataSource dataSource = new BasicDataSource();
        dataSource.setDriverClassName(byEnvironment("datasource.mysql.driver"));
        dataSource.setUrl(byEnvironment("datasource.mysql.url"));
        dataSource.setUsername(byEnvironment("datasource.mysql.user"));
        dataSource.setPassword(byEnvironment("datasource.mysql.password"));
        return dataSource;
    }

    private String byEnvironment(String before) {
        String key = before + "." + env.getProperty("environment");
        return env.getProperty(key);
    }
}
```

## application.properties

```
server.port=9000

spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
spring.jpa.hibernate.ddl-auto=none

# datasources

# DEV
datasource.mysql.url.dev=jdbc:mysql://33.33.33.1/flywaydemodev
datasource.mysql.driver.dev=com.mysql.jdbc.Driver
datasource.mysql.user.dev=root
datasource.mysql.password.dev=root

# TEST
datasource.mysql.url.test=jdbc:mysql://33.33.33.1/flywaydemotest
datasource.mysql.driver.test=com.mysql.jdbc.Driver
datasource.mysql.user.test=root
datasource.mysql.password.test=root

# PREPROD
datasource.mysql.url.preprod=jdbc:mysql://33.33.33.1/flywaydemopreprod
datasource.mysql.driver.preprod=com.mysql.jdbc.Driver
datasource.mysql.user.preprod=root
datasource.mysql.password.preprod=root

# dev / test / preprod, change for different environment database
environment=dev
```

## Run with 
```
environment=dev
```

![dev app](https://github.com/peterszatmary/just-like-that/blob/master/imgs/flyway-demo/dev-app.png)

## Run with 
```
environment=test
```

![test app](https://github.com/peterszatmary/just-like-that/blob/master/imgs/flyway-demo/test-app.png)

## Run with 
```
environment=preprod
```

![preprod app](https://github.com/peterszatmary/just-like-that/blob/master/imgs/flyway-demo/preprod-app.png)
