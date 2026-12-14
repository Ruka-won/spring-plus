# SPRING PLUS


## ✅ 구현 내용

### Lv1-1. `@Transactional` 읽기 전용 오류 해결
- **문제:** 할 일 저장 시 `Connection is read-only` 에러 발생
- **원인:** `TodoService` 클래스에 `@Transactional(readOnly = true)`가 걸려 있어, 저장 메서드도 읽기 전용 트랜잭션으로 실행됨
- **해결:** `saveTodo()`에 `@Transactional`을 따로 선언해 클래스 설정을 덮어씀

### Lv1-2. 유저 닉네임 추가 및 JWT 포함
- `User` 테이블에 `nickname` 컬럼 추가 (중복 허용)
- 회원가입 시 `nickname` 입력 (`@NotBlank`)
- JWT payload에 `nickname` 클레임 추가 → 프론트엔드에서 토큰으로 닉네임 확인 가능
- 닉네임이 없는 기존 유저는 토큰에 `nickname` 클레임이 포함되지 않음
![JWT-Decoded.png](images/JWT-Decoded.png)

### Lv1-3. 할 일 검색 조건 추가 (JPQL)
- `weather`, 수정일 기간(`startDate`, `endDate`)으로 검색 가능
- 모든 조건은 **선택**이며, 값이 없으면 해당 조건은 무시
- 기간은 수정일(`modifiedAt`) 기준
    - 시작: 해당 날짜 00:00 **이상**(>=)
    - 끝: 다음 날 00:00 **미만**(<) (종료일 하루 전체 포함)
