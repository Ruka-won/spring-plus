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

### Lv1-4. 컨트롤러 테스트 수정
- **문제:** `todo_단건_조회_시_todo가_존재하지_않아_예외가_발생한다()` 테스트 실패 (`AssertionError`)
- **원인:** `InvalidRequestException` 발생 시 `GlobalExceptionHandler`는 **400 Bad Request**로 응답하는데, 테스트는 **200 OK**를 기대함
- **해결:** 테스트의 기대값을 실제 동작에 맞게 수정
    - `status().isOk()` → `status().isBadRequest()`
    - `HttpStatus.OK` → `HttpStatus.BAD_REQUEST` (`$.status`, `$.code`)

### Lv1-5. AOP 실행 대상 및 시점 수정
- **요구사항:** `UserAdminController.changeUserRole()` **실행 전** 관리자 접근 로그 남기기
- **문제:** 포인트컷이 `UserController.getUser()`를 가리키고, `@After`로 실행 **후**에 동작함
- **해결:**
    - 포인트컷 대상: `UserController.getUser` → `UserAdminController.changeUserRole`
    - 실행 시점: `@After` → `@Before`



### Lv2-6. JPA Cascade로 담당자 자동 등록
- **요구사항:** 할 일 생성 시, 생성한 유저가 **담당자로 자동 등록**되어야 함 (JPA `cascade` 활용)
- **문제:** `Todo` 생성자에서 `new Manager(user, this)`로 담당자를 만들지만, `managers` 테이블에 저장되지 않음
- **원인:**
  - JPA는 기본적으로 연관된 엔티티에 작업을 **전달하지 않음**
  - `todoRepository.save(newTodo)`는 새 엔티티라 내부에서 `persist`를 호출하지만, `Todo`만 저장되고 리스트 안의 `Manager`는 저장되지 않음
- **해결:** `managers` 필드에 `cascade = CascadeType.PERSIST` 추가 → `Todo` 저장 시 `Manager`도 함께 저장
  - `@OneToMany(mappedBy = "todo")` → `@OneToMany(mappedBy = "todo", cascade = CascadeType.PERSIST)`
- **참고:** `comments`는 할 일 생성 **후에** 따로 저장하므로 삭제만 전달(`REMOVE`)하고, `managers`는 할 일 생성 **시 함께** 저장되어야 하므로 `PERSIST` 적용
- **테이블 적용 확인 이미지 ⬇️**
![PERSIST-적용확인.png](images/PERSIST-%EC%A0%81%EC%9A%A9%ED%99%95%EC%9D%B8.png)

### Lv2-7. 댓글 목록 조회 N+1 문제 해결
- **요구사항:** `CommentController.getComments()` 호출 시 발생하는 N+1 문제 해결
- **문제:** 댓글 목록 조회 쿼리 1번 + 댓글 작성자(`User`) 조회 쿼리가 댓글 수만큼(N번) 추가 발생
- **원인:**
  - `Comment.user`는 `FetchType.LAZY` → 댓글 조회 시 유저는 프록시(가짜 객체)로만 채워짐
  - 기존 JPQL의 `JOIN c.user`는 테이블 **연결만** 할 뿐, 유저 데이터를 함께 가져오지 않음
  - 서비스의 for문에서 유저 정보에 접근할 때마다 유저 조회 쿼리 발생
- **해결:** `@EntityGraph`로 유저를 함께 조회하도록 수정 → **쿼리 1번**으로 댓글 + 유저 조회
  - `@EntityGraph(attributePaths = {"user"})` 추가 (`attributePaths`에는 DB 이름이 아닌 **엔티티 필드 이름** 사용)
  - EntityGraph가 JOIN을 처리하므로 JPQL의 `JOIN c.user` 제거
- **결과:** `comments`와 `users`를 JOIN한 쿼리 **1번**만 실행됨
- **N+1 문제해결 확인 이미지⬇️**
- ![N+1문제해결.png](images/N%2B1%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0.png)


<br>

### Lv2-8. JPQL → QueryDSL 변경
- **요구사항:** JPQL로 작성된 `findByIdWithUser`를 QueryDSL로 변경 (N+1 문제가 발생하지 않도록)
- **설정:**
  - `build.gradle`에 QueryDSL 의존성 추가
  - `QuerydslConfig`에서 `JPAQueryFactory`를 Bean으로 등록
  - `./gradlew clean compileJava` 실행 → 엔티티 기반 Q클래스(`QTodo`, `QUser`) 생성
- **구조:** Spring Data JPA의 커스텀 Repository 방식 사용

| 파일 | 역할 |
|---|---|
| `TodoRepositoryCustom` | QueryDSL 메서드 **선언** (인터페이스) |
| `TodoRepositoryImpl` | QueryDSL로 **실제 구현** (클래스 이름 끝이 `Impl`이어야 Spring이 자동 연결) |
| `TodoRepository` | `JpaRepository`와 `TodoRepositoryCustom`을 함께 상속 → 기존 `@Query` 메서드 삭제 |

- **구현:**
  - `leftJoin(todo.user, user).fetchJoin()`으로 Todo 조회 시 User를 함께 조회 → **쿼리 1번** (N+1 방지)
  - `fetchOne()`으로 결과 1건 조회, 결과가 없으면 `null`이므로 `Optional.ofNullable()`로 감싸서 반환
- **결과:** `todos`와 `users`를 LEFT JOIN한 쿼리 **1번**만 실행됨

<br>

### Lv2-9. Spring Security 도입
- **요구사항:** 기존 `Filter`와 `ArgumentResolver` 기반 인증을 Spring Security로 변경 (JWT 토큰 방식과 권한 기능은 유지)
- **변경 전 구조:**
  - `FilterConfig`로 `JwtFilter`를 모든 URL(`/*`)에 등록
  - `JwtFilter`가 토큰 검증 후 `request.setAttribute()`로 유저 정보 저장 + `/auth` 통과, `/admin` 권한 검사를 if문으로 처리
  - `AuthUserArgumentResolver`가 request에서 값을 꺼내 `@Auth AuthUser`로 컨트롤러에 전달
- **변경 후 구조:**

| 역할 | 변경 전 | 변경 후 |
|---|---|---|
| 필터 등록 | `FilterConfig` | `SecurityConfig` (`SecurityFilterChain`) |
| 유저 정보 저장 | `request.setAttribute()` | `SecurityContextHolder`에 `Authentication` 저장 |
| URL 권한 검사 | `JwtFilter` 안의 if문 | `authorizeHttpRequests` 규칙 |
| 컨트롤러에서 유저 받기 | `@Auth AuthUser` + ArgumentResolver | `@AuthenticationPrincipal AuthUser` |

- **SecurityConfig:**
  - JWT + REST API 방식이므로 `csrf`, `httpBasic`, `formLogin` 비활성화
  - 세션을 사용하지 않도록 `SessionCreationPolicy.STATELESS` 설정
  - `/auth/**` → `permitAll()`, `/admin/**` → `hasRole("ADMIN")`, 나머지 → `authenticated()`
  - `addFilterBefore()`로 `JwtFilter`를 `UsernamePasswordAuthenticationFilter` 앞에 등록
- **JwtFilter:**
  - `Filter` → `OncePerRequestFilter`로 변경 (요청당 1번 실행)
  - 토큰의 Payload(Claims)로 `AuthUser` 생성 → principal로 사용
  - `hasRole()`은 `ROLE_` 접두사를 기대하므로 권한을 `"ROLE_" + userRole`로 생성
  - `UsernamePasswordAuthenticationToken(authUser, null, authorities)`를 `SecurityContextHolder`에 저장
- **삭제:** `FilterConfig`, `WebConfig`, `AuthUserArgumentResolver`, `@Auth`