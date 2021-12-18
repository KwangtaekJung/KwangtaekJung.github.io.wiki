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

## 웹 애플리케이션과 영속성 관리
- 스프링 컨테이너의 기본 전략
  - 트랙잭션 범위의 영속성 컨텍스트
- OSIV
  - 과거 OSIV: 요청 당 트랜잭션
  - 스프링 OSIV: 비지니스 계층 트랜잭션

## Spring과 Transaction
- Spring과 Transaction
  - 트랜잭션 종료 시: flush and then commit or roll back(트랙잭션 안에서 예외가 발생한 경우)
- Spring Test와 Transaction
  - @Test에서 @Transactional을 걸고 테스트하면 기본적으로 commit이 아닌 roll back 된다.
    - 트랙잰셕 종료 시: flush and then roll back
    - em.flush() 시켜도 flush만 일어날 뿐 결국에는 roll back 되므로 DB에 값이 저장되지 않는다.
  - commit하려면 @Rollback(false)로 설정해야 한다.
  
## Open Session In View
- TODO

## Transactional Rollback
- @Transactional은 RuntimeException과 그 자식들인 언체크(Unckecked) 예외만 롤백한다.  
  만약 체크 예외가 발생해도 롤백하고 싶다면 @Transactional(rollbackFor = Exception.calss)처럼 롤백할 예외를 지정해야 한다.  
- noRollbackFor에 지정하면 Exception이 발생해도 Rollback이 되지 않는다.

- 참고:
  - https://skyblue300a.tistory.com/15
  - https://reiphiel.tistory.com/entry/understanding-of-spring-transaction-management-practice
  - https://techblog.woowahan.com/2606/
  - https://brunch.co.kr/@purpledev/8


### 트랜잭션 전파
- 트랜잭션 전파란 트랜잭션의 경계에서 이미 진행중인 트랜잭션이 있거나 없을 때 어떻게 동작할 것인가를 결정하는 방식을 의미한다. 
- 예를 들어 어떤 A 작업에 대한 트랜잭션이 진행중이고 B 작업이 시작될 때 B 작업에 대한 트랜잭션을 어떻게 처리할까에 대한 부분이다.

- 1. A의 트랜잭션에 참여(PROPAGATION_REQUIRED)
  - B의 코드는 새로운 트랜잭션을 만들지 않고 A에서 진행중이 트랜잭션에 참여할 수 있다. 이 경우 B의 작업이 마무리 되고 나서, 
  - 남은 A의 작업(2)을 처리할 때 예외가 발생하면 A와 B의 작업이 모두 취소된다. 왜냐하면 A와 B의 트랜잭션이 하나로 묶여있기 때문이다.

- 2. 독립적인 트랜잭션 생성(PROPAGATION_REQUIRES_NEW)
  - 반대로 B의 트랜잭션은 A의 트랜잭션과 무관하게 만들 수 있다. 이 경우 B의 트랜잭션 경계를 빠져나오는 순간 B의 트랜잭션은 독자적으로 커밋 또는 롤백되고, 
  - 이것은 A에 어떠한 영향도 주지 않는다. 즉, 이후 A가 (2)번 작업을 하면서 예외가 발생해 롤백되어도 B의 작업에는 영향을 주지 못한다.

- 3. 트랜잭션 없이 동작(PROPAGATION_NOT_SUPPORTED)
  - B의 작업에 대해 트랜잭션을 걸지 않을 수 있다. 만약 B의 작업이 단순 데이터 조회라면 굳이 트랜잭션이 필요 없을 것이다.

>이렇듯 이미 진행중인 트랜잭션이 어떻게 영향을 미칠 수 있는가에 대한 부분이 트랜잭션 전파 속성이다. 트랜잭션을 시작하는 것처럼 보이는 getTransaction() 코드가 begin이 아닌 get으로 이름이 지어진 이유도 여기에 있다. 해당 트랜잭션은 다른 트랜잭션에 묶여있을 수 있기 때문이다. 위에서 설명한 대표적인 처리 방법 외에도 다양한 처리 방법을 지원하고 있다.
