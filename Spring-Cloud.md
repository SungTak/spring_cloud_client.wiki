Zuul -----------------------------------------------------------
- Gate Way의 역할, 사용자 요청을 먼저 받음

pom.xml
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-zuul</artifactId>
	<version>1.2.3.RELEASE</version>
</dependency>
```

Appliction.java
```java
package com.edu.springcloud.client2;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.zuul.EnableZuulProxy;

/**
 * Zuul은 오픈 서버, 입구(게이트웨이)
 * 설정의 라우터는 내부 서버, 접근 불가(가정)
 * 라우터의 이름이 books -> books/read
 * 
 * @author SungTak
 *
 */
@EnableZuulProxy // zuul의 핵심 설정
@SpringBootApplication
public class EduSpringClient2Application {

	public static void main(String[] args) {
		SpringApplication.run(EduSpringClient2Application.class, args);
	}
}
```

Filter.java
```java
package com.edu.springcloud.client2;

import javax.servlet.http.HttpServletRequest;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import com.netflix.zuul.ZuulFilter;
import com.netflix.zuul.context.RequestContext;

@Component
public class ZuulSimpleFilter extends ZuulFilter {
	private static Logger log = LoggerFactory.getLogger(ZuulSimpleFilter.class);

	@Override
	public Object run() {
		RequestContext ctx = RequestContext.getCurrentContext();
		HttpServletRequest request = ctx.getRequest();

		log.info(String.format("%s request to %s", request.getMethod(), request.getRequestURL().toString()));
		return null;
	}

	@Override
	public boolean shouldFilter() {
		return true;
	}

	@Override
	public int filterOrder() {
		return 1;
	}

	@Override
	public String filterType() {
		return "pre";
	}

}
```

appliction.properties
```properties
zuul.routes.books.url=http://10.67.72.76:8080
zuul.routes.images.url=http://10.67.16.49:9001
server.port=9001
```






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