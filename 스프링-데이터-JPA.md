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