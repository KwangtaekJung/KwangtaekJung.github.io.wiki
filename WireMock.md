## WireMock 
- [Spring Boot에 WireMock 적용해보자](https://ktko.tistory.com/entry/Spring-Boot-Test-%EB%B0%A9%EB%B2%95)
  > 테스트 목적으로 사용할 수 있는 웹 서버이다.  
  > 특정 포트로 지정한 규칙과 매칭된 HTTP 요청이 들어오면 지정한 응답을 전송한다.  
  > 따라서 실제 웹 서버가 존재하지 않더라도 HTTP Client를 테스트할 수 있다.
- 주요 용어
  - **stub**: 테스트에서 호출된 요청에 대한 결과를 미리 준비하여 제공한다.
  - **mock**: 호출에 대한 기대를 명세하고, 해당 내용에 따라 동작하도록 코드로 작성된 프로그래밍된 객체(MockMVc)
- Stand Alone 적용 방법
- Spring Boot 적용 방법
  - testImplementation("org.springframework.cloud:spring-cloud-starter-contract-stub-runner")