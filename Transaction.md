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


## Spring과 Transaction
- Spring과 Transaction
  - TODO
- Sprint Test와 Transaction
  - TODO

## Open Session In View
- TODO

## Transactional Rollback
- 
- https://skyblue300a.tistory.com/15
- https://reiphiel.tistory.com/entry/understanding-of-spring-transaction-management-practice
- https://techblog.woowahan.com/2606/
- https://brunch.co.kr/@purpledev/8