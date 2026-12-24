# Spring Boot 학습 노트 · 이메일 중복 확인 API

`account-service-learning`에서 배운 Spring Boot 개념을 그림으로 정리했다. 예제 환경은 Java 17, Spring Boot 4.1.0, Gradle 9.5.1, MySQL 8.0이다.

| 복습할 질문 | 바로 가기 |
|---|---|
| 같은 입력을 두고 검증 결과가 다른 이유는? | [입력 검증과 정규식](#입력-검증과-정규식) · [오류 코드와 다국어](#오류-코드와-다국어) |
| DB와 SQL은 각각 어디서 정할까? | [DB 연결과 스키마 관리](#db-연결과-스키마-관리) · [JPA와 MyBatis](#jpa와-mybatis) |
| 객체는 누가 만들고 언제 재사용할까? | [Bean과 의존성 주입](#bean과-의존성-주입) · [Configuration과 프록시](#configuration과-프록시) |
| 컴파일과 실행 단계에서 각각 무엇이 필요할까? | [Gradle과 Lombok](#gradle과-lombok) · [직접 확인하기](#직접-확인하기) · [복습 문제](#스스로-설명해-보기) |

## 입력 검증과 정규식

### `abc`는 어떤 검사를 통과할까?

```mermaid
flowchart LR
    I["입력값 abc"] --> N["@NotBlank · 값이 있는가?"]
    I --> S["@Size · 100자 이내인가?"]
    I --> P["@Pattern · 공백이 없는가?"]
    I --> E["@Email · 이메일 형식인가?"]
    N --> Y["통과"]
    S --> Y
    P --> Y
    E --> F["형식 오류"]
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class I base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class Y ok
    classDef bad fill:#fff0e7,stroke:#c16936,color:#7e3712
    class F bad
```

`AuthController`의 `@Valid`가 네 가지 규칙을 검사하도록 한다. `abc`는 공백이 없고 길이 제한도 지키지만 이메일 형식 검사에서 실패한다.

`CheckEmailRequest.java`에 이메일 입력 규칙을 선언했다.

```java
@NotBlank(message = "{email.required}")
@Email(message = "{email.invalid}")
@Size(max = 100, message = "{email.max-length}")
@Pattern(regexp = "(?U)\\S+", message = "{email.whitespace}")
private String email;
```

| 규칙 | 검사하는 내용 | 실패 예시 |
|---|---|---|
| `@NotBlank` | 필수 입력 여부 | 필드 누락, `null`, 빈 문자열, 일반 공백만 입력 |
| `@Email` | 이메일 형식 | `abc` |
| `@Size(max = 100)` | 이 서비스의 최대 길이 | 101자 이메일 |
| `@Pattern` | 문자열 전체에 공백이 없는지 | `"ming @example.com"` |

`@Email`은 `null`을 허용하므로 필수 입력을 검사할 때 `@NotBlank`를 함께 쓴다. 형식 검사를 통과해도 메일함의 존재나 소유권까지 확인되지는 않는다.

### `"(?U)\\S+"`를 한 글자씩 읽기

Java 문자열에서 `\\`는 백슬래시 하나를 표현한다. 정규식 엔진이 실제로 받는 값은 `(?U)\S+`다.

| 표현 | 뜻 |
|---|---|
| `(?U)` | 공백 등 문자 종류를 Unicode 기준으로 판단한다. |
| `\s` | 공백 문자 하나에 일치한다. |
| `\S` | 공백이 아닌 문자 하나에 일치한다. |
| `+` | 바로 앞 조건을 한 번 이상 반복한다. |

여기서 `@Pattern`은 문자열 전체를 검사한다. `"a b"`의 일반 공백뿐 아니라 `"a　b"`의 전각 공백(`U+3000`)도 거절한다. `(?U)`를 빼면 기본 `\s`가 전각 공백을 공백으로 인식하지 못한다.

`?`의 위치도 중요하다. 문자열 전체를 검사할 때 `(U)`는 글자 `U` 하나, `(U?)`는 빈 문자열 또는 `U`에 일치한다. `(?U)`는 검사 옵션을 켠다. 소문자 `(?u)`는 대소문자를 무시하는 `i` 옵션과 함께 Unicode 대소문자 비교에 쓰인다.

관련 문서에서 [Java 정규식 옵션](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html)과 [Spring의 요청 본문 검증](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html)을 확인할 수 있다.

## 오류 코드와 다국어

### 언어를 바꾸면 무엇이 달라질까?

```mermaid
flowchart TD
    A["@Email 검증 실패"] --> B["검증 규칙 이름 · Email"]
    A --> C["번역 키 · email.invalid"]
    B --> D["code · EMAIL_INVALID_FORMAT"]
    C --> E{"요청 언어"}
    E -->|한국어| K["messages.yml"]
    E -->|영어| L["messages_en.yml"]
    K --> M["message · 선택한 언어의 문구"]
    L --> M
    D --> R["HTTP 400 응답"]
    M --> R
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class D,M base
    classDef bad fill:#fff0e7,stroke:#c16936,color:#7e3712
    class R bad
```

`{"email":"abc"}`에 대한 두 응답을 비교하면 `code`는 같고 `message`만 바뀐다.

| `Accept-Language` | `code` | `message` |
|---|---|---|
| `ko` | `EMAIL_INVALID_FORMAT` | 이메일 형식이 올바르지 않습니다. |
| `en` | `EMAIL_INVALID_FORMAT` | Please enter a valid email address. |

- **언어 선택**은 `MessageConfig`의 `localeResolver`가 맡는다. 헤더가 없거나 지원하는 언어가 없으면 한국어를 사용한다.
- **문구 조회**는 `MessageSource`가 맡는다. `@Email(message = "{email.invalid}")`의 키로 한국어(`messages.yml`) 또는 영어(`messages_en.yml`) 문구를 찾는다.
- **응답 작성**은 `AuthValidationHandler`가 맡는다. `@Valid` 검증이 실패해 발생한 `MethodArgumentNotValidException`에서 오류를 꺼내 `ValidationErrorResponse`에 담는다. 이 처리기는 `AuthController`에만 적용한다.

### 한 입력에 오류가 두 개라면?

`" ming@example.com"`은 공백 검사와 이메일 형식 검사에 동시에 걸릴 수 있다. 현재 처리기는 `EmailError` 열거형 순서로 **가장 먼저 안내할 이유 하나**를 선택한다.

| 우선순위 | 안내할 이유 | 번역 키 | 응답 코드 |
|---|---|---|---|
| 1 | 필수 입력 누락 | `email.required` | `EMAIL_REQUIRED` |
| 2 | 공백 포함 | `email.whitespace` | `EMAIL_CONTAINS_WHITESPACE` |
| 3 | 길이 초과 | `email.max-length` | `EMAIL_TOO_LONG` |
| 4 | 형식 오류 | `email.invalid` | `EMAIL_INVALID_FORMAT` |

`@Size`의 최대 길이는 100이다. 번역 파일에는 `이메일은 {max}자 이하여야 합니다.`라고 적어 검증기가 실제 제한값을 채우도록 했다.

### 왜 번역용 YAML에는 별도 설정이 필요할까?

Spring Boot가 `application.yml`의 서버 설정을 읽는 기능과 언어별 문구를 찾는 기능은 별개다. 기본 메시지 자동 설정은 `messages.properties`를 찾는다. 이 프로젝트에서는 `MessageConfig`가 `.yml` 파일을 읽고 `YamlPropertiesFactoryBean`으로 아래 구조를 `email.invalid` 키로 변환한다.

```yaml
email:
  invalid: 이메일 형식이 올바르지 않습니다.
```

**클라이언트와 맞출 기준**은 공백을 보존하는 정책, 길이 제한, 통과·실패 예시, 오류 코드다. 앱은 바로 안내할 수 있는 입력을 먼저 검사하고 서버는 다시 검증한다. 앱에서 처리를 분기할 때는 `code`를 사용하고 서버가 번역한 `message`는 화면에 표시한다.

참고할 문서는 [Spring Boot의 메시지 자동 설정](https://docs.spring.io/spring-boot/reference/features/internationalization.html)과 [검증 메시지 처리](https://docs.spring.io/spring-boot/4.1/reference/io/validation.html)다.

## DB 연결과 스키마 관리

### `18080`, `23307`, `3306`은 어디에 쓰일까?

```mermaid
flowchart TD
    A["application.yml"] -->|server.port| B["Spring Boot · 18080"]
    A -->|spring.datasource.url| C["DataSource · 127.0.0.1:23307"]
    C -->|Docker 포트 연결| D["컨테이너의 MySQL · 3306"]
    D --> E[("account_learning")]
    E --> F["users 테이블"]
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class B,C base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class E ok
```

클라이언트가 호출할 때는 `18080`을 쓴다. Mac에서 실행 중인 Spring Boot가 MySQL에 연결할 때는 `23307`을 쓰고, Docker가 이를 컨테이너 내부의 `3306`으로 전달한다.

`application.yml`의 연결 설정 일부다. 계정과 비밀번호는 생략했다.

```yaml
spring:
  application:
    name: account-service-learning
  datasource:
    url: jdbc:mysql://127.0.0.1:23307/account_learning
  jpa:
    hibernate:
      ddl-auto: update

server:
  address: 127.0.0.1
  port: 18080
```

`spring.application.name`은 애플리케이션 이름이다. 접속할 DB는 `spring.datasource.url`의 마지막 부분인 `account_learning`이 결정한다. 읽고 쓸 테이블은 `User.java`의 `@Table(name = "users")`에서 확인한다.

Docker의 `mysql:8.0`에서 `mysql`은 이미지 이름이고 `8.0`은 태그다. 학습용 컨테이너 이름은 `account-service-learning-mysql`이다.

**누가 YAML을 읽을까?** Spring Boot는 `@ConfigurationProperties`를 통해 `spring.datasource` 아래 설정을 `DataSourceProperties` 같은 객체에 연결한다. 자동 설정이 이를 사용해 DB 연결을 제공하는 `DataSource` Bean을 준비한다. Hibernate는 이 연결을 사용한다. [Spring Boot의 데이터 소스 설정](https://docs.spring.io/spring-boot/reference/data/sql.html)에서 지원하는 키를 확인할 수 있다.

### `ddl-auto: update`는 어디까지 할까?

이 학습 환경에서는 서버가 시작될 때 Hibernate가 엔티티와 연결된 DB의 테이블 구조를 비교하고, 없는 `users` 테이블을 생성했다. MySQL 서버와 `account_learning` 데이터베이스는 미리 준비했다.

| 값 | 동작 |
|---|---|
| `none` | Hibernate가 스키마 생성·수정·검증을 수행하지 않는다. |
| `validate` | 엔티티와 테이블 구조가 맞는지 확인한다. |
| `update` | 인식할 수 있는 스키마 차이를 반영한다. |
| `create` | 시작할 때 기존 매핑 대상 테이블을 삭제하고 다시 만든다. |
| `create-drop` | 시작할 때 다시 만들고 정상 종료 시 삭제한다. |

공유 DB에서는 컬럼 이름 변경, 데이터 이전, 배포 순서까지 관리해야 한다. 이런 환경에서는 Flyway 같은 도구로 변경 이력을 남기고 Hibernate는 `validate`로 구조를 확인하는 방식을 고려한다.

## JPA와 MyBatis

### 같은 메소드 이름에서 SQL을 찾는 두 가지 방법

```mermaid
flowchart TD
    A["existsByEmail(email)"] -->|현재 프로젝트| J["Spring Data JPA"]
    A -->|비교 예제| M["MyBatis"]
    J --> B["메소드 이름을 해석해 쿼리 구성"]
    B --> C["Hibernate가 SQL 생성"]
    M --> D["namespace와 id로 검색"]
    D --> E["매퍼 XML에서 작성한 SQL 선택"]
    C --> F[("MySQL에서 실행")]
    E --> F
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class J,M base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class F ok
```

여기서는 JPA의 메소드 이름 기반 조회와 MyBatis의 XML 매핑을 비교한다. 둘 다 `DataSource`를 통해 DB 연결을 얻는다.

### 선언만 한 `existsByEmail`은 누가 실행할까?

`UserRepository.java`의 전체 인터페이스는 다음과 같다.

```java
public interface UserRepository extends JpaRepository<User, Long> {
    boolean existsByEmail(String email);
}
```

Spring Data JPA는 인터페이스를 찾아 메소드 호출을 대신 처리할 **프록시 객체**를 Bean으로 등록한다. 개발자는 필요한 조회 메소드의 이름과 타입을 선언한다.

| 이름의 부분 | 의미 |
|---|---|
| `exists` | 조건을 만족하는 데이터가 있는지 `boolean`으로 반환한다. |
| `By` | 이 뒤부터 조회 조건이 시작된다. |
| `Email` | `User.email` 필드를 기준으로 찾는다. |

`User`에 `email`을 추가하는 것만으로 `existsByEmail`이 생기지는 않는다. 반면 `save`나 `findAll`은 `JpaRepository`가 제공하므로 다시 선언할 필요가 없다. [Spring Data 쿼리 키워드](https://docs.spring.io/spring-data/jpa/reference/repositories/query-keywords-reference.html)에서 메소드 이름에 사용할 수 있는 표현을 확인할 수 있다.

### 각 기술의 역할

| 이름 | 이 요청에서 하는 일 |
|---|---|
| JPA | 자바 객체와 관계형 DB를 연결하는 표준 API와 규칙을 정의한다. |
| Hibernate | JPA를 구현하고 DB에 맞는 SQL을 생성·실행한다. |
| Spring Data JPA | Repository 인터페이스와 메소드 이름을 이용해 조회를 구성한다. |
| MySQL Connector/J | JDBC를 통해 MySQL과 통신한다. |

`spring-boot-starter-data-jpa`가 필요한 라이브러리를 함께 가져오므로 JPA 표준과 구현체인 Hibernate를 프로젝트에서 함께 사용하게 된다.

### 예전에 사용한 MyBatis와 비교하기

같은 이메일 조회를 MyBatis로 표현한 **비교 예제**다. 현재 학습 프로젝트는 JPA를 사용한다.

```java
// 설정 클래스에서 탐색할 패키지를 지정
@MapperScan("example.repository")
```

```java
package example.repository;

public interface UserRepository {
    boolean existsByEmail(String email);
}
```

```xml
<mapper namespace="example.repository.UserRepository">
    <select id="existsByEmail" resultType="boolean">
        SELECT EXISTS(SELECT 1 FROM users WHERE email = #{email})
    </select>
</mapper>
```

- `@MapperScan`이 **어떤 인터페이스를 등록할지** 결정한다. 위와 같이 패키지만 지정하면 그 안의 매퍼 인터페이스에 `@Repository`가 없어도 된다.
- MyBatis가 읽어 둔 XML의 `namespace`와 `id`가 **어떤 SQL을 실행할지** 결정한다. 각각 인터페이스의 전체 이름과 메소드 이름에 대응한다.
- `SqlSessionFactory`에 연결한 `DataSource`가 **어느 DB를 사용할지** 결정한다. 예전 프로젝트의 `sessionFactory.setDataSource(dataSource)`가 이 역할을 했다.

`@Repository`를 탐색 조건으로 직접 지정하는 설정도 가능하다. 이전에 확인한 프로젝트들은 패키지를 기준으로 탐색했다. [MyBatis의 매퍼 등록 방식](https://mybatis.org/spring/mappers.html)을 참고한다.

### 왜 서비스에서 트랜잭션을 시작하고 캐시는 두지 않았을까?

`UserService.java`는 조회 작업의 범위를 다음처럼 표현한다.

```java
@Transactional(readOnly = true)
public boolean isEmailRegistered(String email) {
    return userRepository.existsByEmail(email);
}
```

`readOnly = true`는 읽기 작업이라는 의도와 최적화 힌트를 전달한다. 모든 쓰기를 강제로 차단하거나 조회 직후의 상태까지 보장하지는 않는다. 이메일에는 고유 인덱스가 있고, 별도 캐시를 두면 가입이나 탈퇴 직후에 오래된 결과가 남을 수 있다. 우선 DB를 조회하고 필요성이 확인되면 캐시를 검토한다.

### 같은 이메일로 동시에 가입한다면?
```mermaid
sequenceDiagram
    participant A as 가입 처리 A
    participant DB as DB
    participant B as 가입 처리 B
    A->>DB: 가입 여부 확인
    DB-->>A: 미가입
    B->>DB: 같은 이메일로 가입 여부 확인
    DB-->>B: 미가입
    A->>DB: 가입 정보 저장
    DB-->>A: 저장 성공
    B->>DB: 같은 이메일로 저장 시도
    DB-->>B: UNIQUE 제약으로 중복 거절
```

두 사람이 조회를 마친 시점에는 둘 다 미가입으로 보일 수 있다. **중복 확인은 이메일을 예약하지 않는다.** 그림은 `UNIQUE` 제약이 필요한 이유를 설명하기 위한 예시다. 현재 프로젝트는 가입 여부를 확인하는 단계까지 구현했다.

## Bean과 의존성 주입

### `new UserService(...)`를 한 적이 없는데 어떻게 호출할까?

**Bean은 Spring이 관리하는 객체다.** 아래 화살표는 생성자에 어떤 객체를 전달하는지 보여준다.

```mermaid
flowchart TD
    A["Spring Data JPA"] -->|프록시 생성| R["UserRepository"]
    R -->|생성자에 전달| S["UserService"]
    S -->|생성자에 전달| C["AuthController"]
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class R,S base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class C ok
```

Spring 컨테이너는 객체를 만들고 보관하고 필요한 곳에 연결한다. 이렇게 객체가 필요한 의존성을 외부에서 전달받는 것을 **의존성 주입(DI)**이라고 한다.

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;
    // 조회 메소드 생략
}
```

`@RequiredArgsConstructor`가 컴파일할 때 다음과 같은 생성자를 만든다.

```java
public UserService(UserRepository userRepository) {
    this.userRepository = userRepository;
}
```

Spring은 위 생성자에 `UserRepository`를 전달한다. 생성자가 하나면 `@Autowired`를 생략할 수 있다.

### 클래스에 붙이는 표시와 메소드에 붙이는 표시

| 표시 | 언제 사용하는가 | 프로젝트에서 찾을 곳 |
|---|---|---|
| `@Component` | 특별한 계층 구분 없이 Spring이 객체를 관리하면 될 때 | 아래 역할별 어노테이션의 바탕 |
| `@Service` | 업무 규칙이나 작업의 경계를 나타내는 클래스 | `UserService` |
| `@Repository` | 직접 구현한 DB 접근 클래스를 등록할 때. 관련 설정이 있으면 DB 예외 변환의 대상이 된다. | 현재 `UserRepository`는 Spring Data가 별도로 등록 |
| `@RestController` | HTTP 요청을 처리하고 응답 본문을 작성할 때 | `AuthController` |
| `@Configuration` | Bean을 어떻게 만들고 연결할지 한 클래스에 정의할 때 | `MessageConfig` |
| `@Bean` | 메소드가 반환한 객체를 Spring에 등록할 때 | `localeResolver()`, `messageSource()` |

`@Service`는 `@Component`의 한 종류다. 이 프로젝트의 `UserService`에 둘 중 어느 것을 붙여도 Bean으로 등록된다. `@Service`라는 이름이 역할을 더 잘 드러낸다. 트랜잭션 설정은 `@Transactional`이 맡는다.

### 설정 클래스에도 왜 `@Bean`을 쓸까?

`@Configuration`이 붙은 클래스 안에는 설정을 돕는 일반 메소드도 있을 수 있다. **어떤 메소드의 반환값을 Spring이 관리할지** 따로 표시하는 것이 `@Bean`이다.

```java
@Bean
public LocaleResolver localeResolver() {
    AcceptHeaderLocaleResolver resolver = new AcceptHeaderLocaleResolver();
    resolver.setSupportedLocales(List.of(Locale.KOREAN, Locale.ENGLISH));
    resolver.setDefaultLocale(Locale.KOREAN);
    return resolver;
}
```

여기서 `new`는 개발자가 작성한다. Spring이 이 메소드를 실행하고 반환값을 `localeResolver`라는 이름으로 관리한다. 외부 라이브러리 객체를 만들면서 지원 언어까지 설정하는 경우에 유용하다.

| 시점 | 누가 무엇을 하는가 |
|---|---|
| 기본 설정으로 서버를 시작할 때 | Spring이 `localeResolver()`를 호출해 언어를 결정할 객체를 준비한다. |
| HTTP 요청을 처리할 때 | Spring MVC의 `DispatcherServlet`이 등록된 객체를 사용한다. `resolveLocale(request)`가 이번 요청의 언어를 결정한다. |
| 검증 오류 문구가 필요할 때 | `MessageSource`가 결정된 언어와 키에 맞는 문구를 찾는다. |

`localeResolver()`는 객체를 만드는 메소드이고, `resolveLocale(request)`는 그 객체가 제공하는 기능이다.

## Configuration과 프록시

프록시는 호출을 먼저 받아 필요한 처리를 하는 객체다. 앞에서 본 Repository 프록시는 쿼리 호출을 처리한다. 여기서는 설정 클래스에서 `@Bean` 메소드를 직접 부를 때 Spring이 하는 일을 살펴본다.

### 같은 객체를 쓰는 경우와 새 객체가 생기는 경우

아래 예제에서는 `EmailSender`가 기본 싱글톤 Bean으로 등록돼 있다. `SignupService`를 만들 때 어떤 객체가 들어갈까?

```mermaid
flowchart TD
    A["EmailSender가 필요할 때"]
    A --> B["매개변수로 주입받기"]
    A --> C["emailSender() 직접 호출"]
    B -->|Spring이 전달| F["등록된 객체 A"]
    C -->|proxyBeanMethods = true| D["프록시가 Bean을 조회"]
    C -->|proxyBeanMethods = false| E["메소드 안의 new 실행"]
    D --> F
    E --> G["별도 객체 B"]
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class A,C base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class F ok
    classDef bad fill:#fff0e7,stroke:#c16936,color:#7e3712
    class G bad
```

**주입받으면 설정과 관계없이 A를 쓴다.** 메소드를 직접 호출하는 경로에서만 `proxyBeanMethods` 설정이 차이를 만든다.

### `@Configuration` 대신 `@Component`를 붙이면?

둘 다 내부의 `@Bean`을 등록할 수 있다. 차이가 잘 드러나는 상황은 **한 `@Bean` 메소드가 다른 `@Bean` 메소드를 직접 부를 때**다.

다음은 객체를 비교하기 위한 별도 예제다. `EmailSender`와 `SignupService`는 학습 프로젝트에 구현된 기능이 아니다.

```java
@Configuration
class MailConfig {
    @Bean
    public EmailSender emailSender() {
        return new EmailSender();
    }

    @Bean
    public SignupService signupService() {
        return new SignupService(emailSender());  // 직접 호출
    }
}
```

기본값인 `@Configuration(proxyBeanMethods = true)`에서는 Spring이 설정 클래스를 상속한 프록시를 만든다. `emailSender()`를 직접 호출하면 프록시가 Spring 컨테이너에 등록된 Bean을 찾는다. 기본 싱글톤 범위에서는 같은 인스턴스를 받는다.

`@Component` 또는 `@Configuration(proxyBeanMethods = false)`에서는 위 직접 호출이 일반 Java 메소드처럼 실행된다. `new EmailSender()`가 한 번 더 실행되어 서비스에 별도 객체가 전달된다.

### 직접 호출을 없애는 방법

```java
@Bean
public SignupService signupService(EmailSender emailSender) {
    return new SignupService(emailSender);  // Spring이 전달한 객체 사용
}
```

학습 중 같은 조건으로 실행한 예제에서 다음 결과를 확인했다. 객체 수는 `EmailSender` 생성자가 실행된 횟수다.

| 설정 | `SignupService`가 객체를 받는 방식 | 생성 수 | 등록된 Bean과 같은가? |
|---|---|---|---|
| `@Configuration` 기본값 | 메소드 직접 호출 | 1개 | 예 |
| `@Configuration(proxyBeanMethods = false)` | 메소드 직접 호출 | 2개 | 아니요 |
| `@Configuration(proxyBeanMethods = false)` | 매개변수 주입 | 1개 | 예 |

**`false`가 싱글톤을 끄는 걸까?** 세 경우 모두 컨테이너에서 같은 이름의 Bean을 두 번 조회하면 동일한 객체가 나왔다. 차이는 개발자가 직접 호출한 메소드에서 생겼다.

**왜 `false`를 쓸까?** 직접 호출을 가로챌 필요가 없으면 Spring이 설정 클래스용 하위 클래스를 생성하고 JVM에 로딩하는 작업을 생략할 수 있다. 추가 클래스 정보를 저장할 메모리도 줄어든다. 이 실험에서 측정한 것은 객체 수와 동일성이다. 서버 시작 시간이나 메모리 절감량은 측정하지 않았다.

현재 `MessageConfig`는 기본값인 `true`를 사용한다. 두 Bean 메소드가 서로 직접 호출하지 않으므로 `false`도 가능한 구조다. 이 옵션은 설정 클래스의 메소드 호출에만 관여한다. 트랜잭션이나 Repository 프록시는 별도로 동작한다.

참고 자료는 [Spring의 Bean 등록 방식](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html)과 [Bean 메소드 매개변수 주입](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html)이다.

## Gradle과 Lombok

### Lombok은 언제 필요하고 MySQL 드라이버는 언제 필요할까?

```mermaid
flowchart TD
    A["소스 코드 · @Getter"] --> C["자바 컴파일러"]
    B["Lombok 처리기"] -->|컴파일 단계| C
    C --> D["getEmail 메소드가 들어 있는 .class"]
    D --> E["실행 JAR"]
    M["MySQL 드라이버"] -->|runtimeOnly| E
    E --> F["서버 실행 · DB 연결"]
    classDef base fill:#e9f2ff,stroke:#5079b8,color:#163d6f
    class B,M base
    classDef ok fill:#e6f6ef,stroke:#378365,color:#14523e
    class E ok
```

컴파일할 때 Lombok이 만든 메소드는 `.class` 파일에 남는다. 서버는 이 메소드를 호출할 수 있다. MySQL 드라이버는 실행 중 JDBC가 DB와 통신할 때 필요하므로 실행 JAR에 포함한다.

### 왜 의존성을 서로 다른 곳에 선언할까?

`build.gradle`에서 라이브러리가 필요한 시점을 기준으로 지정한다.

| Gradle 설정 | 역할 | 사용 예 |
|---|---|---|
| `implementation` | 애플리케이션을 컴파일하고 실행할 때 사용 | Web MVC, Validation, Spring Data JPA |
| `compileOnly` | 소스 컴파일에 필요한 타입을 제공 | Lombok의 `@Getter` 등을 인식 |
| `annotationProcessor` | 컴파일러가 실행할 어노테이션 처리기를 지정 | Lombok이 접근자와 생성자 생성 |
| `runtimeOnly` | 실행 시에만 필요한 구현체를 제공 | MySQL Connector/J |
| `testImplementation` | 테스트를 컴파일하고 실행할 때 사용 | Spring Boot 테스트 도구 |
| `testRuntimeOnly` | 테스트를 실행할 때 사용 | JUnit Platform Launcher |

`org.projectlombok:lombok`에서 앞부분은 그룹, 뒷부분은 모듈 이름이다. 이 프로젝트는 Spring Boot와 의존성 관리 플러그인을 함께 적용한다. Spring Boot의 BOM은 서로 맞춰 사용할 라이브러리 버전 목록이다. 목록에서 관리하는 의존성은 버전을 생략할 수 있다.

Lombok을 두 줄에 선언하는 이유는 **어노테이션 타입을 읽는 일**과 **그 어노테이션을 처리하는 도구를 실행하는 일**이 구분되기 때문이다. 일반적인 Java 어노테이션 처리기를 직접 만들 때도 어노테이션 선언과 컴파일 중 실행할 처리기를 따로 만든다. 표준 처리기는 새 소스 파일 생성에 주로 쓰며, 기존 클래스에 메소드를 추가하는 Lombok은 컴파일러 내부 구조도 활용한다.

| Lombok 어노테이션 | 이 프로젝트에서 생기는 코드 |
|---|---|
| `@Getter`, `@Setter` | `CheckEmailRequest.getEmail()`과 `setEmail(...)` |
| `@RequiredArgsConstructor` | `UserService(UserRepository userRepository)`처럼 초기화되지 않은 `final` 필드를 받는 생성자 |
| `@AllArgsConstructor` | `new CheckEmailResponse(registered)`에 사용하는 생성자 |
| `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | JPA 엔티티를 위한 `protected User()` |

## 직접 확인하기

실습 명령은 별도 학습 프로젝트인 `account-service-learning`의 루트에서 Java 17로 실행한다. IDE에서는 `AccountServiceLearningApplication`의 `main`을 실행해도 된다.

### 1. 서버를 띄우기 전에 검증하기

```bash
./gradlew test
./gradlew build
```

`CheckEmailApiTest`는 실제 요청 처리 코드를 거치되 `UserRepository`를 테스트 대역으로 바꾼다. MySQL이 꺼져 있어도 실행할 수 있다.

- 잘못된 입력 10건에서 `400`, 오류 코드, 번역 문구, Repository 호출이 없었는지 검사한다.
- 정상 입력 2건에서 가입 여부가 `true`와 `false`일 때 모두 `200`인지 검사한다.
- 실제 MySQL 연결과 SQL 실행은 별도의 서버 요청으로 확인한다.

실패하면 터미널의 첫 실패 원인과 `build/reports/tests/test/index.html`을 본다. 빌드 오류의 상세 호출 경로는 `./gradlew build --stacktrace`로 확인할 수 있다.

### 2. 컴파일 결과와 실행 파일을 비교하기

```bash
javap -classpath build/classes/java/main ind.ming.forus.auth.api.dto.CheckEmailRequest
jar tf build/libs/account-service-learning-0.0.1-SNAPSHOT.jar | grep -E 'mysql-connector-j|lombok'
```

첫 명령에서는 직접 작성하지 않은 `getEmail()`과 `setEmail(...)`을 찾을 수 있다. 두 번째 명령에서는 MySQL 드라이버가 나오고 Lombok 라이브러리는 나오지 않는다. 이미 생성된 메소드는 서버에서도 그대로 호출할 수 있다.

### 3. 실제 서버로 요청 보내기

기존 학습용 컨테이너가 중지된 경우에만 시작한다. IDE에서 이미 서버를 실행했다면 `bootRun`은 건너뛴다.

```bash
docker start account-service-learning-mysql
./gradlew bootRun
```

`bootRun`은 Gradle로 Spring Boot 애플리케이션을 실행하는 작업이다. 서버를 켜 둔 채 다른 터미널에서 아래 요청을 보낸다.

```bash
curl -i 'http://127.0.0.1:18080/api/auth/check-email' \
  -H 'Content-Type: application/json' \
  -H 'Accept-Language: ko' \
  -d '{"email":" ming@example.com"}'
```

| 한 번에 한 가지씩 바꾸기 | 예상 결과 |
|---|---|
| 위 요청 그대로 | `400`, `EMAIL_CONTAINS_WHITESPACE`, 한국어 안내 |
| `ko`를 `en`으로 변경 | 같은 상태와 코드, 영어 안내 |
| 이메일 앞의 공백 제거 | `200`, DB에 따라 `registered` 값이 달라짐 |
| 이메일을 `abc`로 교체 | `400`, `EMAIL_INVALID_FORMAT` |

DB의 테이블 정의와 가입 여부를 직접 비교할 때는 다음 명령으로 접속한다. 비밀번호는 프롬프트에서 입력한다.

```bash
docker exec -it account-service-learning-mysql mysql -u learning -p account_learning
```

```sql
SHOW CREATE TABLE users;
SELECT EXISTS(SELECT 1 FROM users WHERE email = 'ming@example.com');
```

위 SQL은 결과를 비교하기 위한 예시다. Hibernate가 생성하는 실제 SQL 문장과는 다를 수 있다.

### 4. 디버거에서 확인할 두 지점

IDE에서 서버를 디버그 모드로 실행한 뒤 두 곳에 중단점을 설정한다.

1. `AuthController`의 `userService.isEmailRegistered(...)` 호출 줄
2. `AuthValidationHandler`의 `return new ValidationErrorResponse(...)` 줄

같은 이메일에 공백 한 칸만 넣었다가 빼 본다. 정상 입력은 첫 번째, 공백이 포함된 입력은 두 번째 중단점에서 멈춘다. 두 번째 중단점에서 `error.getCode()`, `reason.name()`, `error.getDefaultMessage()`를 비교하면 검증 규칙이 API 응답으로 바뀌는 순간을 볼 수 있다.

## 스스로 설명해 보기

<details>
<summary>공백이 섞인 이메일이 형식 검사에도 걸리면 어떤 이유를 먼저 보여줄까?</summary>

`AuthValidationHandler`는 `EmailError`에 정한 순서에 따라 공백 오류를 형식 오류보다 우선한다. 검증 어노테이션을 적어 둔 순서와는 별개다.

</details>

<details>
<summary>이메일 앞 공백을 제거해서 조회하면 어떤 약속을 어길까?</summary>

공백을 포함한 입력은 그대로 거절한다는 규칙을 어긴다. 검증 오류를 반환하면 사용자가 원래 입력을 수정할 수 있고 불필요한 DB 조회도 피한다.

</details>

<details>
<summary>getEmail()과 existsByEmail()은 누가 언제 준비할까?</summary>

`getEmail()`은 Lombok이 컴파일할 때 만든다. `existsByEmail()`은 개발자가 인터페이스에 선언하고 Spring Data JPA가 서버에서 호출을 처리할 객체를 준비한다.

</details>

<details>
<summary>MessageConfig에 proxyBeanMethods = false를 적용하면 영어 요청이 실패할까?</summary>

현재 두 Bean 메소드는 서로 직접 호출하지 않는다. 따라서 그 옵션을 꺼도 요청 언어 선택과 YAML 조회에 필요한 Bean은 각각 등록된다.

</details>
