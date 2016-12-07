Zuul 
- Gate Way의 역할, 사용자 요청을 먼저 받음

Eureka ----------------------------------------------------------
- DNS처럼 각 서비스, Zuul들의 정보를 등록

pom.xml(maven)
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-eureka</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Appliction.java
```java
package com.edu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;

@SpringBootApplication
@EnableEurekaClient
public class SpringEurekaApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringEurekaApplication.class, args);
	}
}
```

appliction.properties
```properties
server.port=9200

# 유레카는 dns로 보면된다.
eureka.instance.lease-renewal-interval-in-seconds=1
eureka.instance.lease-expiration-duration-in-seconds=2
eureka.instance.hostname=localhost2
eureka.instance.non-secure-port=9200

# http://10.67.69.71:8761 에서 붙은 서버들 확인 가능
eureka.client.service-url.defaultZone=http://10.67.69.71:8761/eureka/

# grouping
spring.application.name=customer-service
```