- [SLF4J란?](https://livenow14.tistory.com/63)
  ```
  SLF4J(Simple Logging Facade for Java)는 이름에서 확인할 수 있듯이,  
  java.util.logging, logback 및 log4j와 같은 다양한 로깅 프레임 워크에 대한 
  추상화(인터페이스) 역할을 하는 라이브러리입니다.
  ```
- [[Spring boot] logstash에 로그를 보내자.](https://twowinsh87.github.io/etc/2019/05/30/etc-springboot-logbackAndLogstash/)
- [[ELK Stack 로그 수집 3/4] Spring Boot 로그 설정](https://hello-startup.tistory.com/4)
- [[스프링부트 (6)] Spring Boot 로그 설정(2) - DB로그(log4jdbc)](https://goddaehee.tistory.com/207)
- [MSA 환경에서 Zipkin을 활용해 로그 트레이싱하기](https://engineering.linecorp.com/ko/blog/line-ads-msa-opentracing-zipkin/)
  ```
  MSA의 경우에는 각 서비스의 복잡도가 낮아지고 역할 분담이 용이하지만 클라이언트의 요청을 받았을 때 
  여러 개의 마이크로 서비스 간에 통신이 발생해 로그를 확인하기 어려운 문제가 있습니다.

  이런 문제를 해결하기 위한 방법으로 OpenTracing이 알려져 있습니다. 
  OpenTracing은 간단히 말해 애플리케이션 간 분산 추적을 위한 표준이라고 할 수 있습니다. 
  이 표준의 대표적인 구현체로 Jaeger와 Zipkin이 있는데요. 
  LINE Ads에서는 Java와 Spring 프레임워크 환경에서 손쉽게 연동할 수 있는 Zipkin을 선택했습니다.
  ```