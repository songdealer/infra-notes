# Servlet, DispatcherServlet, Spring IoC는 어떻게 연결될까?

작성일: 2026-12-23

iOS 앱이 `URLSession`으로 `GET /users/1`을 보냈다. 서버에는 `UserController`를 직접 생성하는 코드도, `getUser(1)`을 호출하는 코드도 보이지 않는다. 그런데 어떻게 응답이 돌아올까?

- **누가 객체를 준비할까?** Spring IoC 컨테이너가 컨트롤러를 만들고 필요한 서비스를 생성자로 주입한다.
- **누가 메서드를 호출할까?** Tomcat이 요청을 `DispatcherServlet`에 넘기면, Spring MVC가 요청에 맞는 컨트롤러 메서드를 찾아 호출한다.

이 글은 내장 Tomcat을 사용하는 Spring Boot MVC 앱을 기준으로 두 과정을 살펴본다.

## 1. Tomcat은 Servlet을 어떻게 실행할까?

Servlet은 Java 서버에서 요청을 받아 응답을 만드는 컴포넌트다. Tomcat 같은 **서블릿 컨테이너**는 URL에 매핑된 서블릿을 찾아 요청과 응답 객체를 전달하고, 서블릿의 생명주기를 관리한다.

예를 들어 Jakarta Servlet 환경에서 `GET /hello`를 직접 처리하는 코드는 다음과 같다. Spring Boot 내장 Tomcat에서 이 예제를 실행하려면 `@WebServlet`을 발견할 수 있도록 애플리케이션 설정 클래스에 `@ServletComponentScan`을 추가하고 서블릿을 스캔 범위에 둔다.

```java
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws IOException {
        response.setContentType("text/plain;charset=UTF-8");
        response.getWriter().write("Hello World!");
    }
}
```

| 시점 | 호출되는 메서드 | 역할 |
| --- | --- | --- |
| 인스턴스 초기화 | `init()` | 요청을 처리하기 전에 필요한 자원을 준비한다. |
| 요청 처리 | `service()` | `HttpServlet`은 HTTP 메서드에 따라 `doGet()`, `doPost()` 등을 호출한다. |
| 서비스 종료 | `destroy()` | 컨테이너가 인스턴스를 서비스에서 제외할 때 자원을 정리한다. |

Spring MVC에서도 이 규칙은 그대로 적용된다. 여기서 Tomcat이 호출하는 서블릿이 바로 **`DispatcherServlet`**이다. 여러 요청을 한 곳에서 받아 각 핸들러에 처리를 맡기는 구조를 **프론트 컨트롤러 패턴**이라고 한다.

## 2. 서버가 시작될 때 누가 객체를 만들까?

사용자 조회에 필요한 세 객체를 직접 조립하면 다음과 같다. Swift에서 `AppDIContainer`의 팩토리 메서드가 Repository, UseCase, ViewModel을 차례로 만드는 코드와 비슷하다.

```java
UserRepository repository = new UserRepository();
UserService service = new UserService(repository);
UserController controller = new UserController(service);
```

Spring에서는 각 클래스가 생성자로 필요한 객체를 선언하면 컨테이너가 이 조립을 맡을 수 있다.

| 용어 | 이 예제에서의 의미 |
| --- | --- |
| IoC (제어의 역전) | 객체 생성과 연결을 제어하는 책임을 외부 컨테이너에 맡기는 원칙이다. |
| DI (의존성 주입) | 외부에서 필요한 객체를 전달하는 방식이다. 위 코드처럼 직접 조립해도 생성자 주입이다. |
| Bean (빈) | Spring 컨테이너가 관리하는 객체다. 여기서는 저장소, 서비스, 컨트롤러가 각각 빈이다. |
| `ApplicationContext` | 빈을 등록한 설정을 바탕으로 객체를 생성하고 연결하는 Spring IoC 컨테이너의 대표 인터페이스다. |

### 사용자 조회 예제

Java 17 기준이다. 컴포넌트 스캔 대상 패키지에 아래 클래스를 두고, 데이터베이스 대신 사용자 한 명을 담은 읽기 전용 맵을 사용한다. import는 생략했다.

```java
record UserResponse(long id, String name) {}

@Repository
class UserRepository {
    private final Map<Long, String> names = Map.of(1L, "Min");

    Optional<String> findNameById(long id) {
        return Optional.ofNullable(names.get(id));
    }
}

@Service
class UserService {
    private final UserRepository repository;

    UserService(UserRepository repository) {
        this.repository = repository;
    }

    Optional<String> findName(long id) {
        return repository.findNameById(id);
    }
}

@RestController
@RequestMapping("/users")
class UserController {
    private final UserService service;

    UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    ResponseEntity<UserResponse> getUser(@PathVariable("id") long id) {
        return ResponseEntity.of(
            service.findName(id).map(name -> new UserResponse(id, name))
        );
    }
}
```

Spring은 `@Repository`, `@Service`, `@RestController`가 붙은 클래스를 스캔해 빈으로 등록한다. 위 클래스처럼 생성자가 하나라면 `@Autowired`를 생략할 수 있다. 기본 설정에서 지연 초기화를 지정하지 않은 싱글톤 빈은 보통 애플리케이션 컨텍스트가 초기화될 때 생성된다.

```mermaid
flowchart LR
    R[UserRepository] -->|생성자에 주입| S[UserService]
    S -->|생성자에 주입| C[UserController]
```

이 그림의 화살표는 **어떤 객체를 어디에 주입하는지** 나타낸다. 요청이 들어오면 메서드 호출은 반대 방향으로 진행된다.

## 3. 요청이 들어오면 누가 getUser를 호출할까?

```mermaid
sequenceDiagram
    participant App as iOS 앱
    participant T as Tomcat
    participant D as DispatcherServlet
    participant M as HandlerMapping
    participant A as HandlerAdapter
    participant C as UserController
    participant S as UserService
    participant R as UserRepository

    App->>T: GET /users/1
    T->>D: service(request, response)
    D->>M: 요청과 일치하는 핸들러 조회
    M-->>D: UserController.getUser
    D->>A: 핸들러 실행 요청
    A->>C: getUser(1)
    C->>S: findName(1)
    S->>R: findNameById(1)
    R-->>S: Optional.of("Min")
    S-->>C: Optional.of("Min")
    C-->>A: ResponseEntity.ok(UserResponse)
    Note over A: HttpMessageConverter가 JSON을 응답 본문에 기록
    A-->>D: 처리 완료
    D-->>T: 서블릿 처리 종료
    T-->>App: 200 OK
```

1. **Tomcat**은 서블릿 매핑에 따라 이 요청을 `DispatcherServlet`에 전달한다.
2. **HandlerMapping**은 HTTP 메서드와 경로를 확인한다. 클래스의 `/users`와 메서드의 `/{id}`를 합친 `GET /users/{id}`가 일치한다.
3. **HandlerAdapter**는 경로에서 추출한 문자열 `"1"`을 `long`으로 변환해 컨트롤러 메서드를 호출한다.
4. **UserController**는 이미 주입된 서비스를 통해 이름을 조회한다. `ResponseEntity.of(...)`는 값이 있으면 200, 비어 있으면 404 응답을 만든다.
5. **HttpMessageConverter**는 JSON 응답을 선택한 경우 `UserResponse`를 직렬화해 응답 본문에 쓴다.

| 요청 | 상태 | 응답 본문 |
| --- | --- | --- |
| `GET /users/1` | `200 OK` | `{"id":1,"name":"Min"}` |
| `GET /users/2` | `404 Not Found` | 비어 있음 |
| `GET /users/abc` | `400 Bad Request` | 오류 처리 설정에 따라 달라짐 |

두 실패의 차이는 **컨트롤러가 실행됐는지**다. `/users/2`는 정상적으로 조회를 마쳤지만 사용자가 없어 404를 반환한다. `/users/abc`는 기본 MVC 설정에서 `"abc"`를 `long`으로 변환하는 단계에서 실패하므로 `getUser()`를 호출하기 전에 400을 반환한다.

> 위 세 요청은 Java 17과 Spring Framework 6.2.3의 MockMvc로 검증했다. MockMvc는 실제 서버를 띄우지 않고 Spring MVC의 요청 처리 과정을 테스트한다.

## 4. 두 요청이 동시에 들어오면?

`GET /users/1`과 `GET /users/2`를 서로 다른 스레드가 같은 서블릿과 싱글톤 컨트롤러에서 처리할 수 있다. 이때 컨트롤러에 `private long currentUserId` 필드를 두면 한 요청이 다른 요청의 값을 덮어쓸 수 있다.

예제에서 `service`는 여러 요청이 함께 사용하는 의존성이므로 `final` 필드에 둔다. 요청마다 달라지는 `id`는 메서드 인자로 받아 해당 호출 안에서만 사용한다.

**두 컨테이너의 경계**도 여기서 드러난다. Tomcat은 서블릿의 생명주기와 요청 전달을 담당한다. Spring IoC 컨테이너는 애플리케이션 객체를 조립하고 관리한다. Spring Boot MVC에서는 Spring이 빈으로 만든 `DispatcherServlet`을 Tomcat에 서블릿으로 등록할 수 있다. 한 객체가 두 역할을 연결하는 셈이다.

## 공식 문서

- [Jakarta Servlet 6.0 명세, 2장 — Servlet 인터페이스와 생명주기](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0)
- [Spring Framework — IoC 컨테이너와 빈](https://docs.spring.io/spring-framework/reference/core/beans/introduction.html)
- [Spring MVC — DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring MVC — HandlerMapping과 HandlerAdapter](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/special-bean-types.html)
- [Spring MVC — @ResponseBody와 메시지 변환](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html)
