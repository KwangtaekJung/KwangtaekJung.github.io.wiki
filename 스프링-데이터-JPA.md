### Spring Data JPA
- https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#projections

#### Query Methods
#### Projections
- Interface-based Projections
- Class-based Projections (DTOs)
- Dynamic Projections
#### Filtering, Pagination, Sorting
- Dynamic Filtering (SearchCondition)
  - [Specifications](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#specifications)
  - [QueryDsl Extension](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#core.extensions.querydsl): QuerydslPredicateExecutor
- Dynamic Pagination 
  - [Special Parameter](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.special-parameters): Pageable
- Dynamic Sorting 
  - [Special Parameter](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.special-parameters): Sort



#### 참고
- [JPA, Hibernate, 그리고 Spring Data JPA의 차이점](https://suhwan.dev/2019/02/24/jpa-vs-hibernate-vs-spring-data-jpa/)
- [spring-data-jpa + querydsl 로 개발하기 - 2](https://adrenal.tistory.com/25)
- [JPA로 batch insert 하는 방법](https://ohgym.tistory.com/48)
- [Hibernate Envers](https://kwonnam.pe.kr/wiki/java/hibernate/envers)
  >관계맺은 엔티티 자체는 audit 하지 않고, join column 값의 변화면 검사하고자 한다면   
   관계 매핑에 @Audited(targetAuditMode = RelationTargetAuditMode.NOT_AUDITED) 사용.
- [save와 saveAndFlush 차이](https://happyer16.tistory.com/entry/Spring-jpa-save-saveAndFlush-%EC%A0%9C%EB%8C%80%EB%A1%9C-%EC%95%8C%EA%B3%A0-%EC%93%B0%EA%B8%B0)
  - saveAndFlush()라고 해서 바로 db에 업데이트를 하는 flush가 아니라 쓰기 지연 SQL 저장소 내로 flush를 하는 과정인거 같다. 어째뜬, 효율성 측면에서는 saveAndFlush() 보다는 save()를 권장하는 것 같다.
- [[Spring] Spring Jdbc - batchUpdate()를 사용한 bulk Insert 최적화](https://gksdudrb922.tistory.com/154  )
- [Batch Insert/Update with Hibernate/JPA](https://www.baeldung.com/jpa-hibernate-batch-insert-update)
- [Batch Insert 성능 향상기 1편 - With JPA](https://cheese10yun.github.io/jpa-batch-insert/)
- [Spring JPA Batch Insert 과연 생각대로 동작할까?](https://jaehun2841.github.io/2020/11/22/2020-11-22-spring-data-jpa-batch-insert/#rewrite-%EC%98%B5%EC%85%98)
  - batch_size 설정 시 실제 DB 에 들어가는 쿼리는?? multi-row 형태로 합쳐지는것인가? 단순히 여러 행의 statement가 한꺼번에 수행되는 것인가?
- [spring data jpa batch insert 정리](https://insanelysimple.tistory.com/303)
- [Wrong orderBy dynamic path generation for SELECT DISTINCT JPA-Queries](https://github.com/querydsl/querydsl/issues/1150)