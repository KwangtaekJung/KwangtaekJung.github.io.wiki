## [Spring Boot 로그 설정(1) - Logback](https://goddaehee.tistory.com/206)
- Spring Boot는 SLF4J를 지원하고 SLF4J의 구현체로 기본적으로 Logbac을 채택하고 있다.
- 따라서 별도 설정 없이도 `Logger logger = LoggerFactory.getLogger(Application.class);` 이런 형태로 로그 사용 가능하다.
- 더 편하게 사용하기 위해서 Lombok 의존성을 추가하고 @Slf4j 애노테이션만 붙이면 된다.
- Logback
  ```
  - 자바 오픈소스 로깅 프레임워크,  SLF4J의 구현체  
  - 스프링 부트의 기본으로 설정되어 있어서 사용 시 별도로 라이브러리를 추가하지 않아도 된다.  
  - log4j 등과 성능을 비교했을 때에도 logback이 더 훌륭한 성능을 보여준다.
  - spring-boot-starter-web 안에 spring-boot-starter-logging에 구현체가 있다.  
  - Logback을 이용하여 로깅을 수행하기 위해서 필요한 주요 설정 요소로는 Logger, Appender, Encoder의 3가지가 있다.
  ```
- 참고
  - [[스프링부트 (5)] Spring Boot Log 설정(1) - Logback](https://goddaehee.tistory.com/206)

## [Spring Boot 로그 설정(2) - DB로그(log4jdbc)](https://goddaehee.tistory.com/207)
- [log4jdbc2를 사용해 쿼리 로그 설정하기](https://frozenpond.tistory.com/86)

## [SLF4J란?](https://livenow14.tistory.com/63)
  ```
  SLF4J(Simple Logging Facade for Java)는 이름에서 확인할 수 있듯이,  
  java.util.logging, logback 및 log4j와 같은 다양한 로깅 프레임 워크에 대한 
  추상화(인터페이스) 역할을 하는 라이브러리입니다.
  ```

## [[Spring boot] logstash에 로그를 보내자.](https://twowinsh87.github.io/etc/2019/05/30/etc-springboot-logbackAndLogstash/)

## [[ELK Stack 로그 수집 3/4] Spring Boot 로그 설정](https://hello-startup.tistory.com/4)

## [MSA 환경에서 Zipkin을 활용해 로그 트레이싱하기](https://engineering.linecorp.com/ko/blog/line-ads-msa-opentracing-zipkin/)
  ```
  MSA의 경우에는 각 서비스의 복잡도가 낮아지고 역할 분담이 용이하지만 클라이언트의 요청을 받았을 때 
  여러 개의 마이크로 서비스 간에 통신이 발생해 로그를 확인하기 어려운 문제가 있습니다.

  이런 문제를 해결하기 위한 방법으로 OpenTracing이 알려져 있습니다. 
  OpenTracing은 간단히 말해 애플리케이션 간 분산 추적을 위한 표준이라고 할 수 있습니다. 
  이 표준의 대표적인 구현체로 Jaeger와 Zipkin이 있는데요. 
  LINE Ads에서는 Java와 Spring 프레임워크 환경에서 손쉽게 연동할 수 있는 Zipkin을 선택했습니다.
  ```