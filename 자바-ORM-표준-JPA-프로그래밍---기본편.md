## 참조
- @JoinColumn Annotation explained: https://www.baeldung.com/jpa-join-column


## 예제로 설명드릴께요.
```
------------ 테이블 ------------
Member
- memberId(PK)
- teamId(FK)
Team
- teamId(PK)
------------- 객체 ----------------------
Member {
  @JoinColumn(name="teamId")
  Team team;
}
```
- 여기서 Member와 team이 연관관계가 있는데요. 여기서 @JoinColumn의 name은 FK 이름입니다.
- 이제 조인을 하려면 FK가 조인할 대상 테이블의 컬럼이 있어야겠지요? 이게 바로 referencedColumnName입니다.
- 그런데 referencedColumnName을 사용하지 않는 이유는 바로 referencedColumnName을 생략하면 대상 테이블의 PK로 자동 지정되기 때문입니다.
- 따라서 여기서는 Member.teamId(FK) -> Team.teamId(PK)를 조인하면서 연관관계가 처리됩니다.

- referencedColumnName을 PK가 아닌 다른 컬럼에 직접 지정할 수도 있지만 정규화 관점에서 권장하지는 않습니다.




## 자세한 설명 감사합니다.
- 선생님, referencedColumnName 을 생략하면 대상 테이블의 pk로 자동 지정한다고 했는데,
- JPA 는 대상테이블이 어떤것인지 어떻게 아는 것인가요.?
- @JoinColumn 이 적용되는 필드 타입을 보고 판단한다고 생각하면 되나요.?

- 네 JPA는 대상 테이블을 엔티티를 보고 인지합니다^^
- 다음의 경우 Team 객체가 매핑된 테이블이 대상 테이블이 되는 것이지요.
```
Member {
  @JoinColumn(name="teamId")
  Team team;
}
```