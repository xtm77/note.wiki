# @Transactional

## 문제
1. Dirty Read - 한 트랜잭션이 데이터를 읽었을 때 다른 트랜잭션이 데이터를 수정하고 커밋되지 않은 상황에서 수정된 값을 가져가는 문제. 커밋되지 않고 롤백했을 때 데이터가 또 달라지는 문제.
2. Non-Repeatable Read - 한 트랜잭션에서 같은 조회 쿼리를 두번 날렸을 때 다른 값이 나오는 문제 
3. Phantom Read - 한 트랜잭션에서 일정범위의 데이터를 읽었을 때 데이터가 달라지는 문제

## 격리수준(isolation level)
1. Default(DB 설정을 따름)
2. READ_UNCOMMITED(레벨0) - 커밋되지 않은 데이터 읽음. DirtyRead 이슈 발생
3. READ_COMMITED(레벨1) - 커밋된 데이터 읽음. 
4. REPEATABLE_READ(레벨2) - 선행 트랜잭션이 읽은 데이터는 트랜잭션이 종료될 때까지 후행 트랜잭션이 갱신, 삭제 불가능
5. SERIALIZABLE(레벨3) - 조회되는 대상 데이터는 모두 Shared Lock 걸림. 다른 트랜잭션에서는 수정 불가능.

## readOnly 속성
1. 트랜잭션 읽기 전용
2. 성능 최적화
3. 쓰기 작업 방지
4. 일부 트랜잭션 매니저가 읽기 전용 속성을 무시할 가능성 있음