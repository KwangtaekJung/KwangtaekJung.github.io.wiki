- Spring Boot, H2 Database 외부 접속하기: https://dico.me/java/articles/241/ko
- [Spring] H2 Database: https://sg-choi.tistory.com/531

***

### 1. Embedded Mode
- WEB 의존성 추가 (추가하지 않으면 h2 console 접속 불가)
- H2 의존성 추가
- implementation scope ??
- datasource 설정:
  - spring.datasource.url=jdbc:h2:~/XXXX
  - spring.datasource.username: sa
  - spring.datasource.password: 
### 2. In-Memory Mode
- H2 의존성 추가
- implementation scope ??
- datasource 미 설정
  - datasource 설정도 가능??
    - spring.datasource.url=jdbc:h2:mem:test
### 3. Server Mode
- H2 의존성 추가
- implementation scope ??
- datasource 설정: 
  - spring.datasource.url: jdbc:h2:tcp://localhost/~/XXXX


### Data 'mem:testdb' not found 오류 해결 방법
- application.yml에 spring.datasource 설정 추가
- mvn or gradle에 spring-boot-starter-data-jpa 설정 추가
- 참고: https://timulyslog.tistory.com/591

### JPA와 DB 설정, 동작확인
#### 궁금했던 것 확인
- application.properties or application.ymml 에 datasource 설정하지 않아도,
  - H2 의존성이 설정되어 있으면,
  - 기본적으로 H2Dialect를 설정한다. AppRunner, Test에서 각각 테스트해 볼 수 있다.
    - datasource를 설정하지 않았으니 로그 상에서 database 설정을 찾아서 접근해야 한다.
    - H2 console available at '/h2-console'. Database available at 'jdbc:h2:mem:cdd06e29-9200-439d-becd-5c8c176a1ca4' => 그때 그때 다르겠지?? -> '아니네!!!`
      - `datasource를 설정하지 않아도 jdbd:h2:mem:testdb에 자동으로 테이블이 생성되었다.' 어떻게 설정한걸까??
#### main/resources/application.yml  
```yml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/jpashop
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        #show_sql: true  #System.out에 출력(운영 환경에서는 사용하면 안됨.)
        format_sql: true

logging.level:
  org.hibernate.SQL: debug  #로거에 출력
  # org.hibernate.type: trace
```
- spring.jpa.hibernate.ddl-auto: create
  - 이 옵션은 애플리케이션 실행 시점에 테이블을 drop 하고, 다시 생성한다.
> 참고: 모든 로그 출력은 가급적 로거를 통해 남겨야 한다.  
> show_sql : 옵션은 System.out 에 하이버네이트 실행 SQL을 남긴다.  
> org.hibernate.SQL : 옵션은 logger를 통해 하이버네이트 실행 SQL을 남긴다.  

### H2를 설치하지 않고 Embedded 형태로 사용하는 경우
- 실제 app 구동 시의 경우나 @SpringBootTest의 경우에서 Embedded로 사용할 경우에는 datasource를 다음과 같이 mem 설정해야한다.
```yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password:
    driver-class-name: org.h2.Driver
```


> 주의! application.yml 같은 yml 파일은 띄어쓰기(스페이스) 2칸으로 계층을 만듭니다. 따라서 띄어쓰기 2칸을 필수로 적어주어야 합니다.  

#### 실제 동작하는지 확인하기
- 회원 엔티티
```java
@Entity
@Getter @Setter
public class Member {
  @Id @GeneratedValue
  private Long id;
  private String username;
  ...
}
```
- 회원 리포지토리
```java
@Repository
public class MemberRepository {
  @PersistenceContext
  EntityManager em;
  public Long save(Member member) {
    em.persist(member);
  return member.getId();
}

  public Member find(Long id) {
    return em.find(Member.class, id);
  }
}
```
- 테스트
```java
import jpabook.jpashop.domain.Member;
import jpabook.jpashop.repository.MemberRepository;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.transaction.annotation.Transactional;
import javax.persistence.EntityManager;
@RunWith(SpringRunner.class)
@SpringBootTest
public class MemberRepositoryTest {

  @Autowired MemberRepository memberRepository;

  @Test
  @Transactional  // import org.springframework.transaction.annotation.Transactional
  @Rollback(false)
  public void testMember() {
    Member member = new Member();
    member.setUsername("memberA");
    Long savedId = memberRepository.save(member);
    Member findMember = memberRepository.find(savedId);
    Assertions.assertThat(findMember.getId()).isEqualTo(member.getId());
    Assertions.assertThat(findMember.getUsername()).isEqualTo(member.getUsername());
    Assertions.assertThat(findMember).isEqualTo(member); //JPA 엔티티 동일성 보장
  }
}
```

#### H2 console 접근 허용
- http://localhost:8080/h2-console로 접근 가능함.
```yml
spring:
  h2:
    console:
      enabled: true
```

### port 변경
```yml
server.port: 8081
```

#### 쿼리 파라미터 로그 남기기
- 로그에 다음을 추가하기 org.hibernate.type : SQL 실행 파라미터를 로그로 남긴다. (이걸로는 부족함. 외부 라이브러리도 써보자.)  
- 외부 라이브러리 사용
  - https://github.com/gavlyukovskiy/spring-boot-data-source-decorator
- 스프링 부트를 사용하면 이 라이브러리만 추가하면 된다.
  - implementation 'com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.5.6'
> 참고: 쿼리 파라미터를 로그로 남기는 외부 라이브러리는 시스템 자원을 사용하므로, 개발 단계에서는 편하게 사용해도 된다.  
  하지만 운영시스템에 적용하려면 꼭 성능테스트를 하고 사용하는 것이 좋다.