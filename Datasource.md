## Spring과 H2 DB
- ymal 설정
  - spring boot에서는 아래와 같은 yaml 설정을 하지 않아도 h2 의존성만 설정되어 있으면 자동으로 H2를 사용할 수 있다.??
```
spring:
  config:
    activate:
      on-profile: test
  jpa:
    database: H2
```

## Spring Boot에서 Datasource를 설정하는 방법, 그리고 HikariCP 연동하기
- Spring Boot에서 HikariCP를 기본으로 사용하기 때문에 별도 설정이 필요하지 않다. 
### 자동 설정
  - application.yml or application.properties에 설정한다.
```
spring:
  datasource:
    url: jdbc:h2:mem://localhost/~/XXX
    username: XXXX
    password: XXXX
    dirver-class-name: org.h2.Driver

    # HikariCP-specific settings (optional, as Spring Boot uses HikariCP by default)
    hikari:
      connection-timeout: 30000
      maximum-pool-size: 10
```

### 수동 설정 (코드에서 Java Configuration 이용)
- Datasource를 2개 이상 설정해야 하는 경우는 수동 설정이 필요하다.
```
@Configuration
public class DataSourceConfig {

    @Bean
    @Primary
    public DataSource dataSource() {
        return DataSourceBuilder.create()
                .url("jdbc:mysql://localhost:3306/mydb")
                .username("username")
                .password("password")
                .driverClassName("com.mysql.cj.jdbc.Driver")
                .build();
    }
}
```
```
@Bean(name = "datasource")
@Primary
@ConfigurationProperties("spring.datasource.hikark")
public DataSource dataSource() {
    return DataSourceBuilder.create()
             .type(HikariDataSource.class)
             .build();
}
```
```
@Configuration
public class DataSourceConfig {

    @Primary
    @Bean(name = "dataSource1")
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource1() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Bean(name = "dataSource2")
    @ConfigurationProperties(prefix = "datasource2")
    public DataSource dataSource2() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Bean(name = "jdbcTemplate1")
    public JdbcTemplate jdbcTemplate1(@Qualifier("dataSource1") DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }

    @Bean(name = "jdbcTemplate2")
    public JdbcTemplate jdbcTemplate2(@Qualifier("dataSource2") DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```
  - HikariCP를 수동 설정하는 경우 application.yml에서 jdbc-url을 바라보도록 되어 있기 때문에 datasource 설정을 아래와 같이 변경해주어야 한다.
```
spring:
  datasource:
    hikari:
      jdbc-url: jdbc:mysql://localhost:3306/mydb
    username: username
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
```
  - 자동/수동에 따라 설정이 변경되면 불편하므로 SpringBoot에서는 HikariCP 설정이 다음과 같이 추가되어 있다.
```
spring:
  datasource:
    hikari:
      jdbc-url: jdbc:mysql://localhost:3306/mydb
      username: username
      password: password
      driver-class-name: com.mysql.cj.jdbc.Driver
```

### 포인트
- 자동 설정으로는 동시에 2개 이상의 datasource를 설정할 수 없다.
- 동시에 2개 이상의 datasource를 설정하고 싶으면 수동 설정한다.
- profile에 따라서 별도로 설정은 가능하다.
```
spring:
  profiles:
    active: local

---
spring:
  config:
    activate:
      on-profile: local
  datasource:
    hikari:
      jdbc-url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
      username: sa
      password:
      driver-class-name: org.h2.Driver

---
spring:
  config:
    activate:
      on-profile: mysql
  datasource:
    hikari:
      jdbc-url: jdbc:mysql://localhost:3316/springbatch?useUnicode=true&characterEncoding=utf8
      username: root
      password: pass
      driver-class-name: com.mysql.cj.jdbc.Driver
```

### 참고
- [Spring Boot & HikariCP Datasource 연동하기](https://jojoldu.tistory.com/296)