## Transaction
- 하나의 논리적 기능을 수행하기 위한 작업의 단위, 한꺼번에 모두 수행되어야 하는 일련의 연산들
- 데이터 베이스 관리 시스템 또는 유사한 시스템에서 상호 작용의 단위
- 하나의 트랜잭션의 Commit되거나 Rollback 된다.
- 

### Hibernate SessionFactory vs. JPA EntityManagerFactory
- Prefer `EntityManagerFactory` and `EntityManager`. They are defined by the JPA standard.
- `SessionFactory` and `Session` are hibernate-specific.
- The Hibernate Session extends the JPA EntityManager.
- EntityManager
  - Entity를 관리하는 역할을 한다.
  - 내부에는 영속성 컨텍스트가 있고 이를 통해 Entiry를 관리한다.
  - 여러 EntityManager가 하나의 영속성 컨텍스트를 공유 가능하다.
- 참고
  - https://jaeho214.tistory.com/73

- EntityManagerFactory는 애플리케이션 구동 시 1개 만들어진다.
  - EntityManagerFactory는 사용자 요청이 올 때마다(Thread 마다) EntityManager를 만든다. 
  - 스프링을 사용할 경우에는 EntityManager가 싱글톤 방식으로 동작하므로 1개를 공유해서 쓴다.
    - EntityManager마다 영속성 컨텍스트가 존재하지만 싱글톤으로 만들어졌으므 영속성 컨텍스트도 1개이다.
    - 어떻게 Thread-safe 한거지??


## Spring과 Transaction
- Spring과 Transaction
  - TODO
- Sprint Test와 Transaction
  - TODO

## Open Session In View
- TODO

## Transactional Rollback
- @Transactional은 RuntimeException과 그 자식들인 언체크(Unckecked) 예외만 롤백한다.  
  만약 체크 예외가 발생해도 롤백하고 싶다면 @Transactional(rollbackFor = Exception.calss)처럼 롤백할 예외를 지정해야 한다.  
- https://skyblue300a.tistory.com/15
- https://reiphiel.tistory.com/entry/understanding-of-spring-transaction-management-practice
- https://techblog.woowahan.com/2606/
- https://brunch.co.kr/@purpledev/8