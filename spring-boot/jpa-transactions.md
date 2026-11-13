# Spring 트랜잭션과 JPA — 포인트 서비스로 이해하기

작성일: 2026-11-13

사내 포인트 서비스를 예로 들어 트랜잭션의 처리 단위, Spring의 동작 원리, JPA의 락과 변경 감지, 멱등성과 재시도를 연결해 정리한다. `@Transactional` 내부 동작과 어노테이션 없는 직접 구현은 2장에서 함께 다룬다.

예시는 Java 17 이상, `jakarta.persistence`를 사용하는 Spring Data JPA와 Hibernate, 단일 관계형 DB를 전제로 한다. DB의 락 설명은 **MySQL 8.4 InnoDB** 기준이다. 다른 DB에서는 지원하는 격리 수준, SQL, 오류 변환을 확인한다. 실무 예시는 JPA로 작성하고, JDBC는 내부 원리를 이해하는 부분에만 사용한다.

`@Transactional`의 import는 `org.springframework.transaction.annotation.Transactional`이다. 기본 롤백 정책을 별도 전역 설정으로 바꾸지 않았다고 가정한다. 웹 요청의 인증은 이미 끝났으며, 서비스의 직원 ID에는 요청 본문이 아닌 인증 정보에서 얻은 값을 전달한다.

## 목차

1. [트랜잭션의 개념과 업무별 처리 단위](#part-1)
2. [동작 원리와 직접 구현: 프록시, 트랜잭션 매니저, JDBC](#part-2)
3. [메서드 호출 관계와 트랜잭션 경계·전파](#part-3)
4. [주요 옵션과 격리 수준](#part-4)
5. [Checked·Unchecked Exception과 롤백 정책](#part-5)
6. [동시 요청과 DB의 자동 락](#part-6)
7. [JPA 조건부 UPDATE와 실패 처리](#part-7)
8. [JPA 비관적 락으로 조회와 수정을 묶기](#part-8)
9. [변경 감지, Flush, Commit의 관계](#part-9)
10. [중복 요청 방지와 재시도](#part-10)
11. [짧은 트랜잭션과 자원 효율·동시성 검증](#part-11)

<a id="part-1"></a>

## 1. 트랜잭션의 개념과 업무별 처리 단위

트랜잭션은 **함께 성공하거나 함께 실패해야 하는 DB 작업의 묶음**이다. 포인트 3,000을 사용한다면 잔액 차감과 사용 내역 저장을 하나로 묶는다.

```text
BEGIN
  지갑 잔액 10,000 → 7,000
  3,000 사용 내역 저장
COMMIT

중간 작업 실패 → ROLLBACK → 잔액과 내역 모두 이전 상태 유지
```

업무에서 말하는 거래 유형과 DB 트랜잭션의 경계는 서로 다른 개념이다.

| 구분 | 예 | 의미 |
|---|---|---|
| 업무상 거래 유형 | 지급, 사용, 환불, 만료 | 어떤 업무가 일어났는가 |
| DB 트랜잭션 | 잔액 변경 + 내역 저장 | 어떤 DB 변경을 함께 확정하는가 |

사용과 며칠 뒤의 환불을 하나의 DB 트랜잭션으로 계속 열어 두지 않는다. 사용 거래를 커밋하고, 환불 시 별도의 거래로 원거래를 참조하는 환불 내역과 잔액 복원을 저장한다. 이미 커밋한 과거 거래의 환불은 새로운 보정 거래이며, 진행 중인 트랜잭션의 `rollback()`과 다르다.

포인트 서비스의 기본 규칙은 다음과 같다.

- 잔액은 음수가 될 수 없다.
- 차감과 해당 사용 내역은 함께 저장한다.
- 같은 사용 요청의 재전송으로 추가 차감하지 않는다.
- 지급·사용·환불·만료 기록을 남겨 잔액 변화를 추적한다.
- 만료일별 포인트가 필요하면 지급 건과 사용 배분 관계를 별도로 설계한다.

ACID를 이 예에 연결하면 다음과 같다.

| 성질 | 포인트 서비스에서의 의미 |
|---|---|
| 원자성(Atomicity) | 차감과 내역 저장이 모두 반영되거나 모두 취소됨 |
| 일관성(Consistency) | 음수 잔액 금지 등 정해 둔 규칙을 만족하는 상태로 전이 |
| 격리성(Isolation) | 동시 거래가 서로의 데이터에 영향을 주는 방식을 제어 |
| 지속성(Durability) | 성공적으로 커밋한 변경을 DB의 내구성 설정에 따라 보존 |

업무 규칙은 애플리케이션과 DB 제약으로 직접 표현해야 한다. `@Transactional`만 붙인다고 모든 업무 규칙이나 동시성 문제가 자동으로 해결되는 것은 아니다.

<a id="part-2"></a>

## 2. 동작 원리와 직접 구현: 프록시, 트랜잭션 매니저, JDBC

### 어노테이션이 외부 DB를 제어하는 과정

어노테이션은 설정 정보다. Spring이 그 정보를 읽고 메서드 호출 전후에 트랜잭션 처리를 수행한다.

```mermaid
sequenceDiagram
    participant C as Controller
    participant P as Spring Proxy
    participant T as Transaction Manager
    participant S as Service / JPA
    participant D as Database
    C->>P: spend()
    P->>T: 트랜잭션 시작 또는 기존 트랜잭션 참여
    T->>D: 연결과 트랜잭션 준비
    P->>S: 실제 메서드 호출
    S->>D: 조회와 변경 SQL
    alt 정상 종료
        P->>T: 커밋 요청
        T->>D: 필요한 flush 후 COMMIT
        P-->>C: 결과 반환
    else 롤백 대상 예외
        P->>T: 롤백 요청
        T->>D: ROLLBACK
        P-->>C: 예외 전달
    end
```

위 그림은 새 트랜잭션을 시작하는 일반적인 흐름이다. 기존 트랜잭션에 참여했다면 최종 커밋은 바깥 경계에서 결정된다. 물리적인 DB 연결 획득 시점도 제공자와 설정에 따라 지연될 수 있다.

JPA에서는 보통 `JpaTransactionManager`가 `EntityManager`와 트랜잭션을 관리하고, Hibernate와 JDBC 드라이버가 실제 DB와 통신한다. 명령형 처리에서는 현재 스레드에 연결된 자원을 Repository가 함께 사용한다. 새 스레드나 `@Async`에 기존 트랜잭션이 자동 전달되지는 않는다. [Spring 선언적 트랜잭션 원리](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-decl-explained.html), [JpaTransactionManager](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html)

### JDBC로 직접 경계를 만들면

다음은 원리 설명용 코드다. `DriverManager`에서 새 연결을 열고 닫으며, 커넥션 풀을 사용하는 실무 구현과는 자원 관리 방식이 다르다.

```java
// File: JdbcTransaction.java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.Properties;

public final class JdbcTransaction {
    @FunctionalInterface
    public interface SqlWork {
        void run(Connection connection) throws SQLException;
    }

    public static void execute(String url, Properties properties, SqlWork work)
            throws SQLException {
        try (Connection connection = DriverManager.getConnection(url, properties)) {
            connection.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            connection.setAutoCommit(false);

            try {
                work.run(connection);
                connection.commit();
            } catch (SQLException | RuntimeException | Error failure) {
                try {
                    connection.rollback();
                } catch (SQLException rollbackFailure) {
                    failure.addSuppressed(rollbackFailure);
                }
                throw failure;
            }
        }
    }
}
```

콜백 안의 조회·차감·내역 저장은 전달받은 **같은 `Connection`**을 사용해야 한다. 내부 메서드가 각자 새 연결을 열면 하나의 로컬 트랜잭션으로 묶이지 않는다. `PreparedStatement.close()`는 문장 자원을 해제하는 동작이며 커밋이 아니다.

이 코드는 checked exception인 `SQLException`에도 직접 롤백한다. Spring의 기본 예외별 롤백 규칙을 그대로 구현한 프록시 코드는 아니다. 풀에서 빌린 연결이라면 연결 상태 복구·반환과 기존 트랜잭션 참여까지 고려해야 하므로 트랜잭션 매니저를 사용한다. [JDBC Connection API](https://docs.oracle.com/en/java/javase/17/docs/api/java.sql/java/sql/Connection.html)

### 어노테이션 없이 JPA를 사용하려면 TransactionTemplate

`TransactionTemplate`에도 같은 `JpaTransactionManager`를 전달하면 JPA 작업을 콜백 안에서 묶을 수 있다. 아래 Repository와 엔티티는 8장에 정의한다.

```java
// File: ProgrammaticPointService.java
import org.springframework.stereotype.Service;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.TransactionDefinition;
import org.springframework.transaction.support.TransactionTemplate;

@Service
public class ProgrammaticPointService {
    private final TransactionTemplate transactions;
    private final PointWalletRepository wallets;

    public ProgrammaticPointService(
            PlatformTransactionManager transactionManager,
            PointWalletRepository wallets) {
        this.transactions = new TransactionTemplate(transactionManager);
        this.transactions.setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        this.wallets = wallets;
    }

    public void subtract(long employeeId, long amount) {
        transactions.executeWithoutResult(status -> {
            PointWallet wallet = wallets.findByEmployeeIdForUpdate(employeeId)
                    .orElseThrow(WalletNotFoundException::new);
            wallet.spend(amount);
        });
    }
}
```

이 예시는 트랜잭션 경계를 만드는 방식만 보여 준다. 완성된 사용 업무에는 8·10장의 내역 저장과 중복 처리가 필요하다. `TransactionTemplate`도 기본 전파가 `REQUIRED`이므로 기존 트랜잭션이 있으면 참여한다. [Spring 프로그램 방식 트랜잭션](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)

<a id="part-3"></a>

## 3. 메서드 호출 관계와 트랜잭션 경계·전파

### A에 붙이면 A가 호출하는 B와 C에도 적용되는가

같은 스레드에서 같은 트랜잭션 자원에 접근한다면, A가 시작한 트랜잭션 안에서 B와 C의 DB 작업도 수행된다. B와 C에 어노테이션이 없어도 된다.

```java
// 흐름 설명용 메서드 일부
@Transactional
public void A() {
    B(); // 잔액 차감
    C(); // 사용 내역 저장
}
```

B가 끝났다고 따로 커밋되는 것이 아니다. C까지 정상 처리하고 바깥 트랜잭션이 끝나야 확정된다. C의 롤백 대상 예외가 A 밖으로 전달되면 B의 DB 변경도 롤백한다.

단, 같은 클래스 안에서 어노테이션이 없는 A가 `this.B()`로 `@Transactional`이 붙은 B를 호출하면 기본 프록시 방식에서는 B의 설정이 가로채지지 않는다. **기존 트랜잭션을 이어 사용하는 것과, 내부 호출로 새 설정을 적용하는 것은 다르다.** `new PointService(...)`로 직접 만든 객체도 Spring 프록시가 아니다. [프록시와 내부 호출 규칙](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)

### propagation의 종류

| 값 | 기존 트랜잭션이 있을 때 | 없을 때 |
|---|---|---|
| `REQUIRED` | 참여 | 새로 생성 |
| `REQUIRES_NEW` | 기존 것을 보류하고 독립 트랜잭션 생성 | 새로 생성 |
| `SUPPORTS` | 참여 | 이 경계에서는 새 트랜잭션을 시작하지 않음 |
| `NOT_SUPPORTED` | 기존 것을 보류하고 비트랜잭션 실행 | 비트랜잭션 실행 |
| `MANDATORY` | 참여 | 예외 |
| `NEVER` | 예외 | 비트랜잭션 실행 |
| `NESTED` | 지원 시 같은 물리 트랜잭션의 세이브포인트 사용 | 새로 생성 |

표는 해당 메서드 경계에 대한 설명이다. 비트랜잭션 메서드가 다른 프록시의 `REQUIRED` 메서드를 호출하면 그 내부에는 새 트랜잭션이 생길 수 있다. [Propagation API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Propagation.html)

포인트 차감과 사용 내역은 보통 `REQUIRED`로 함께 처리한다. 내역 저장에 `REQUIRES_NEW`를 사용해 먼저 커밋하면, 나중에 차감이 롤백되어도 내역이 남을 수 있다. 외부 트랜잭션의 락은 보류 중에도 유지되고 내부 트랜잭션에는 추가 연결이 필요할 수 있다. 내부 예외가 전파되면 외부도 자신의 규칙에 따라 롤백될 수 있다.

`REQUIRED`로 참여한 내부 경계에서 롤백 전용 상태가 되면 바깥 코드가 예외를 잡아도 정상 커밋되지 않을 수 있다. 바깥 커밋 시 `UnexpectedRollbackException`이 발생하는 대표적인 경우다. [Spring 전파 동작](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)

`NESTED`를 JPA 엔티티 변경의 부분 롤백 용도로 사용하지 않는다. JPA 자체는 중첩 트랜잭션을 지원하지 않고, `JpaTransactionManager`의 중첩 허용 기본값도 `false`다. JDBC 세이브포인트를 허용해도 JPA 영속성 컨텍스트의 객체 상태까지 함께 복원되는 것은 아니다.

<a id="part-4"></a>

## 4. 주요 옵션과 격리 수준

### @Transactional 속성

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    readOnly = false,
    timeout = 3
)
```

`3초`는 설정 문법을 보여 주는 예시다. 실제 값은 부하와 쿼리 시간을 측정해 정한다.

| 속성 | 기본값 | 의미 |
|---|---|---|
| `propagation` | `REQUIRED` | 기존 트랜잭션 참여 방식 |
| `isolation` | `DEFAULT` | 새 트랜잭션의 격리 수준 |
| `readOnly` | `false` | 읽기 전용 최적화 힌트 |
| `timeout` | `-1` | 초 단위 제한 시간. `-1`은 시스템 기본값 사용 |
| `timeoutString` | 빈 문자열 | 제한 시간을 문자열·설정 플레이스홀더로 지정 |
| `rollbackFor` | 빈 배열 | 롤백할 예외 타입 추가 |
| `noRollbackFor` | 빈 배열 | 롤백을 유발하지 않을 예외 타입 |
| `rollbackForClassName` | 빈 배열 | 예외 클래스 이름 패턴으로 롤백 규칙 지정 |
| `noRollbackForClassName` | 빈 배열 | 이름 패턴으로 롤백 제외 규칙 지정 |
| `transactionManager` / `value` | 빈 문자열 | 사용할 매니저의 빈 이름·qualifier 지정. 서로 별칭 |
| `label` | 빈 배열 | 설명용 또는 매니저가 지원하는 추가 메타데이터 |

이름 패턴은 부분 문자열과 비슷한 이름까지 매칭할 수 있어 예외 클래스 타입을 지정하는 편이 명확하다. `timeout`과 `timeoutString` 중 하나를 선택한다. 제한 시간은 Java 메서드를 정확한 시각에 강제 종료하는 타이머가 아니며, 적용 방식은 매니저·JPA 제공자·드라이버에 달려 있다. [전체 속성 API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html)

`readOnly = true`는 조회 메서드에 사용한다. Hibernate에서는 자동 flush와 변경 감지 관련 최적화가 적용될 수 있지만 모든 쓰기를 강제로 차단하는 보안 정책은 아니다. 변경 업무에는 사용하지 않는다. [Spring Data JPA 읽기 전용 트랜잭션](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)

### isolation의 종류

| 값 | DB 조회 관점의 의미 |
|---|---|
| `DEFAULT` | 연결의 기본 격리 수준 사용 |
| `READ_UNCOMMITTED` | 다른 트랜잭션의 미커밋 데이터도 읽을 수 있음 |
| `READ_COMMITTED` | 다른 트랜잭션의 커밋된 데이터만 읽음 |
| `REPEATABLE_READ` | 다른 트랜잭션의 변경 때문에 이미 읽은 행의 값이 재조회 시 달라지는 현상 방지 |
| `SERIALIZABLE` | 트랜잭션을 직렬 실행한 것과 같은 결과를 보장 |

- **Dirty read:** 다른 트랜잭션의 미커밋 변경을 읽음.
- **Non-repeatable read:** 같은 행을 다시 조회했더니 다른 트랜잭션의 커밋 때문에 값이 달라짐.
- **Phantom read:** 같은 조회 조건을 반복했더니 해당하는 행의 집합이 달라짐.

표준적인 `REPEATABLE_READ` 설명만으로 phantom read까지 모두 차단한다고 보장할 수 없다. DB별 구현은 다르다. `SERIALIZABLE`도 애플리케이션 전체를 단일 스레드로 실행한다는 뜻은 아니며, 경합·직렬화 실패와 재시도를 고려해야 한다. [Isolation API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Isolation.html)

MySQL InnoDB의 일반 `SELECT`는 MVCC 스냅샷을 사용한다. `READ_COMMITTED`의 각 일반 조회는 새로운 스냅샷을 얻을 수 있지만, 잠금 조회와 `UPDATE`는 수정 가능한 최신 행을 대상으로 동작한다. JPA의 1차 캐시 때문에 같은 엔티티 재조회가 SQL을 실행하지 않는 경우는 DB 격리 수준과 별도로 이해한다. [MySQL 격리 수준](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)

기존 트랜잭션에 `REQUIRED`로 참여하면 자신의 `isolation`, `timeout`, `readOnly`로 바깥 설정을 덮어쓰지 않는다. 매니저의 기본 동작은 기존 설정을 따르는 것이며, 설정 불일치를 거절하도록 별도 검증 옵션을 사용할 수도 있다.

<a id="part-5"></a>

## 5. Checked·Unchecked Exception과 롤백 정책

Checked exception은 컴파일러가 `catch` 또는 `throws` 처리를 요구하는 예외다. 예외 자체는 실행 중에 발생한다.

| Checked exception | 예 |
|---|---|
| `IOException` | 파일·네트워크 입출력 실패 |
| `FileNotFoundException` | 파일을 찾거나 열 수 없음. IOException의 하위 타입 |
| `SQLException` | JDBC 연결·SQL 실행 오류 |
| `ClassNotFoundException` | 이름으로 클래스를 로딩하지 못함 |
| `InterruptedException` | sleep·wait 등 대기 작업 중 인터럽트 |
| `ParseException` | SimpleDateFormat.parse 등의 해석 실패 |

```java
// 메서드 예시: throws는 호출자에게 처리를 넘기는 선언이다.
public String readFile(Path path) throws IOException {
    return Files.readString(path);
}
```

```java
// File: PointImportException.java
public class PointImportException extends Exception {
    public PointImportException(String message) {
        super(message);
    }
}
```

```java
// File: InsufficientPointException.java
public class InsufficientPointException extends RuntimeException {
    public InsufficientPointException() {
        super("잔액이 부족합니다.");
    }
}
```

`RuntimeException`과 하위 타입, `Error`와 하위 타입은 unchecked다. `Exception`을 상속하더라도 `RuntimeException` 계열이면 checked가 아니다. [Java 예외 명세](https://docs.oracle.com/javase/specs/jls/se17/html/jls-11.html)

| 예외가 트랜잭션 경계 밖으로 전달될 때 | Spring 기본 정책 |
|---|---|
| RuntimeException / Error | 롤백 |
| Checked exception | 그 예외만으로 롤백하지 않음 |

```java
// Checked exception인 PointImportException에도 롤백하도록 지정
@Transactional(rollbackFor = PointImportException.class)

// 모든 Exception 계열을 롤백 규칙에 포함
@Transactional(rollbackFor = Exception.class)
```

`noRollbackFor`는 예외를 숨기는 설정이 아니다. 예외는 전달하되 그 예외만으로 롤백을 결정하지 않는다. 이미 rollback-only 상태인 트랜잭션을 커밋 가능하게 되돌리는 기능도 아니다.

예외를 메서드 안에서 잡고 정상 반환하면 프록시는 그 예외를 직접 볼 수 없다. 반대로 Repository나 내부 트랜잭션 경계에서 이미 rollback-only가 된 경우에는 예외를 잡아도 최종 커밋이 실패할 수 있다. [Spring 롤백 규칙](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)

JPA의 `PersistenceException`과 Spring이 변환하는 `DataAccessException`은 runtime 계열이다. Spring Data JPA를 쓰는 서비스에서 DB 실패가 반드시 checked `SQLException`으로 올라오는 것은 아니다. [Spring 예외 변환](https://docs.spring.io/spring-framework/reference/data-access/orm/general.html)

<a id="part-6"></a>

## 6. 동시 요청과 DB의 자동 락

### UPDATE할 때 DB가 알아서 락을 거는가

MySQL InnoDB의 `UPDATE`는 수정할 행에 배타 락을 획득한다. 기본키 등 고유 인덱스로 한 행을 찾으면 잠금 범위를 좁힐 수 있다. 인덱스·검색 조건·격리 수준에 따라 스캔 범위와 잠금 범위는 달라진다. 수정한 행의 락은 해당 트랜잭션의 커밋·롤백까지 유지한다. [InnoDB SQL별 락](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html)

```sql
UPDATE point_wallet
SET balance = balance - 7000
WHERE id = 1 AND balance >= 7000;
```

초기 잔액이 10,000이고 A와 B가 각각 7,000을 차감하려고 할 때:

| 순서 | A | B |
|---|---|---|
| 1 | 행 락 획득, 10,000 → 3,000 | |
| 2 | 내역 저장 | 같은 행의 수정 락 대기 |
| 3 | 커밋, 락 해제 | 대기 종료 |
| 4 | | 갱신된 행의 잔액으로 조건 재확인 |
| 5 | | 3,000은 부족하므로 수정 행 수 0 |

A가 롤백하면 B는 복원된 잔액을 기준으로 처리할 수 있다. 대기 중 타임아웃이나 데드락 오류가 발생하는 경우는 별도의 실패 경로다.

### 자동 락만으로 모든 데이터 레이스를 막는 것은 아니다

```text
A: 일반 SELECT → 잔액 10,000
B: 일반 SELECT → 잔액 10,000
A: Java에서 10,000 - 3,000 = 7,000 계산
B: Java에서 10,000 - 3,000 = 7,000 계산
A: UPDATE ... SET balance = 7000 → 커밋
B: UPDATE ... SET balance = 7000 → 커밋
```

두 UPDATE가 순서대로 실행되어도 이전에 계산한 값을 덮어쓰면 두 번의 차감이 반영되지 않는다. 이것이 lost update의 예다. 각 작업에 `@Transactional`이 있어도 일반 조회와 나중의 덮어쓰기가 자동으로 보호되는 것은 아니다.

해결 방법은 업무에 따라 선택한다.

| 방식 | 적합한 상황 | 고려할 점 |
|---|---|---|
| 조건부 UPDATE | 잔액 차감처럼 조건과 변경을 SQL 하나로 표현 가능 | 결과 행 수로 판정, 벌크 갱신과 영속성 컨텍스트 처리 |
| 비관적 락 | 조회한 값으로 여러 업무 규칙을 검사해야 함 | 대기 시간과 락 유지 구간 |
| 낙관적 락 `@Version` | 충돌이 드물고 재시도할 수 있음 | 충돌 시 실패 처리, 재시도 비용 |

낙관적 락도 DB에 물리적 쓰기 락이 전혀 없다는 뜻은 아니다. 애플리케이션이 조회 시점부터 명시적으로 쓰기 락을 선점하지 않고, 변경 시 버전을 검사하는 전략이다. 7·8장의 예시는 조건부 UPDATE와 비관적 락을 각각 사용한다.

Java의 `synchronized`나 프로세스 내부 락은 다른 서버 프로세스까지 막지 못한다. 여러 서버가 같은 DB를 쓴다면 DB의 동시성 제어와 제약을 기준으로 정확성을 보장한다.

<a id="part-7"></a>

## 7. JPA 조건부 UPDATE와 실패 처리

JPA에서도 JPQL 갱신 쿼리를 선언할 수 있다. 아래 메서드는 다른 방식의 예시이며, 8장의 잠금 조회와 같은 엔티티에 대해 혼용하지 않는 것을 출발점으로 한다.

```java
// File: ConditionalPointWalletRepository.java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ConditionalPointWalletRepository
        extends JpaRepository<PointWallet, Long> {
    @Modifying
    @Query("""
        update PointWallet w
        set w.balance = w.balance - :amount
        where w.employeeId = :employeeId and w.balance >= :amount
        """)
    int subtractIfEnough(@Param("employeeId") long employeeId,
                         @Param("amount") long amount);
}
```

`employeeId`에는 8장처럼 고유 인덱스가 있어야 한다. 서비스의 읽기·쓰기 트랜잭션에서 다음과 같이 호출한다.

```java
// File: ConditionalPointService.java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ConditionalPointService {
    private final ConditionalPointWalletRepository wallets;

    public ConditionalPointService(ConditionalPointWalletRepository wallets) {
        this.wallets = wallets;
    }

    @Transactional
    public void subtract(long employeeId, long amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("사용할 포인트는 양수여야 합니다.");
        }
        int rows = wallets.subtractIfEnough(employeeId, amount);
        if (rows != 1) {
            throw new IllegalStateException("지갑이 없거나 잔액이 부족합니다.");
        }
    }
}
```

위 코드는 조건부 차감의 핵심만 보여 준다. 완전한 포인트 사용 업무에는 같은 트랜잭션의 내역 저장과 10장의 멱등성 처리가 필요하다.

`WHERE`가 맞지 않는 것은 SQL 문법 오류가 아니므로 자동 예외가 발생하지 않는다. 양수 금액과 고유 직원 ID를 전제로 반환값 `1`은 차감 성공, `0`은 조건 불충족이다. `0`만으로 지갑 부재와 잔액 부족을 구분할 수는 없다. 두 이유를 거래 처리 시점에 정확하게 나누려면 8장처럼 잠금 조회 후 검사한다.

`@Modifying`은 갱신 쿼리임을 지정하며 트랜잭션을 대신 시작하지 않는다. JPQL 벌크 UPDATE는 영속성 컨텍스트의 기존 객체를 자동 갱신하지 않는다. 이미 조회한 엔티티와 섞으면 오래된 값이 남을 수 있다. 필요한 경우 **flush → 벌크 갱신 → clear/refresh**를 설계한다. `clearAutomatically = true`는 관리 객체 전체를 분리하므로 미반영 변경 유실과 영향 범위를 먼저 확인하고, 필요하면 `flushAutomatically = true`와 함께 사용한다. 벌크 갱신은 엔티티의 `@Version` 검사도 자동으로 적용하지 않는다. [Spring Data JPA 갱신 쿼리](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html#jpa.modifying-queries), [Hibernate 벌크 변경](https://docs.hibernate.org/orm/6.6/userguide/html_single/#batch-bulk-hql)

<a id="part-8"></a>

## 8. JPA 비관적 락으로 조회와 수정을 묶기

이 장의 파일들은 하나의 예제로 연결된다. 설명을 위해 패키지 선언은 생략했다. 실제 프로젝트에서는 같은 기능 패키지에 두고 Spring의 엔티티·Repository 스캔 범위에 포함한다. 포인트는 소수점 없는 정수이며 `long`으로 표현한다.

### 요청과 응답

직원 ID는 인증 정보에서 얻고, 요청에는 멱등성 키와 사용 금액을 받는다. `SpendCommand` 생성 시 요청 형식과 양수 조건을 확인하고, 잔액 검사는 락을 얻은 후 수행한다.

```java
// File: SpendCommand.java
import java.util.UUID;

public record SpendCommand(UUID requestId, long amount) {
    public SpendCommand {
        if (requestId == null || amount <= 0) {
            throw new IllegalArgumentException("요청 ID와 양수 금액이 필요합니다.");
        }
    }
}
```

```java
// File: SpendResult.java
import java.util.UUID;

public record SpendResult(Long historyId, UUID requestId,
                          long amount, long balanceAfter) {
}
```

### 지갑 엔티티

```java
// File: PointWallet.java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;

@Entity
@Table(name = "point_wallet", uniqueConstraints =
    @UniqueConstraint(name = "uk_wallet_employee", columnNames = "employee_id"))
public class PointWallet {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "employee_id", nullable = false, updatable = false)
    private long employeeId;

    @Column(nullable = false)
    private long balance;

    protected PointWallet() {}

    public PointWallet(long employeeId, long initialBalance) {
        if (employeeId <= 0 || initialBalance < 0) {
            throw new IllegalArgumentException("직원 ID와 초기 잔액을 확인하세요.");
        }
        this.employeeId = employeeId;
        this.balance = initialBalance;
    }

    public void spend(long amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("사용할 포인트는 양수여야 합니다.");
        }
        if (balance < amount) {
            throw new InsufficientPointException();
        }
        balance -= amount;
    }

    public Long getId() { return id; }
    public long getBalance() { return balance; }
}
```

### 사용 내역 엔티티

이 예시의 `PointHistory`는 사용 내역을 저장한다. 지급·환불·만료까지 확장할 때 거래 유형과 원거래 참조를 추가한다. 사용 금액은 양수로 저장하고, 지급과 합산하는 원장에서는 거래 유형에 따른 부호를 적용한다.

```java
// File: PointHistory.java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "point_history", uniqueConstraints =
    @UniqueConstraint(name = "uk_history_wallet_request",
                      columnNames = {"wallet_id", "request_id"}))
public class PointHistory {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "wallet_id", nullable = false, updatable = false)
    private Long walletId;

    @Column(name = "request_id", nullable = false, updatable = false)
    private UUID requestId;

    @Column(nullable = false, updatable = false)
    private long amount;

    @Column(name = "balance_after", nullable = false, updatable = false)
    private long balanceAfter;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    protected PointHistory() {}

    public static PointHistory spent(PointWallet wallet, SpendCommand command) {
        PointHistory history = new PointHistory();
        history.walletId = wallet.getId();
        history.requestId = command.requestId();
        history.amount = command.amount();
        history.balanceAfter = wallet.getBalance();
        history.createdAt = Instant.now();
        return history;
    }

    public void verifySameRequest(SpendCommand command) {
        if (!requestId.equals(command.requestId()) || amount != command.amount()) {
            throw new IdempotencyConflictException();
        }
    }

    public SpendResult toResult() {
        return new SpendResult(id, requestId, amount, balanceAfter);
    }
}
```

`updatable = false`와 setter를 두지 않는 것은 애플리케이션의 변경 경로를 줄인다. DB 관리자나 직접 SQL까지 수정할 수 없게 만드는 보안 제약은 아니다. 감사 기록의 변경·삭제 권한은 별도로 관리한다.

### Repository와 예외

```java
// File: PointWalletRepository.java
import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import java.util.Optional;

public interface PointWalletRepository extends JpaRepository<PointWallet, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select w from PointWallet w where w.employeeId = :employeeId")
    Optional<PointWallet> findByEmployeeIdForUpdate(@Param("employeeId") long employeeId);
}
```

```java
// File: PointHistoryRepository.java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;
import java.util.UUID;

public interface PointHistoryRepository extends JpaRepository<PointHistory, Long> {
    Optional<PointHistory> findByWalletIdAndRequestId(Long walletId, UUID requestId);
}
```

```java
// File: WalletNotFoundException.java
public class WalletNotFoundException extends RuntimeException {
    public WalletNotFoundException() { super("지갑이 없습니다."); }
}
```

```java
// File: IdempotencyConflictException.java
public class IdempotencyConflictException extends RuntimeException {
    public IdempotencyConflictException() {
        super("이미 사용한 요청 ID에 다른 내용을 보낼 수 없습니다.");
    }
}
```

`@Lock(PESSIMISTIC_WRITE)`는 MySQL에서 보통 `SELECT ... FOR UPDATE`로 이어진다. 같은 지갑의 다른 수정은 기다리고, 일반 MVCC 조회는 격리 수준에 맞는 스냅샷을 읽을 수 있다. [JPA 락 설정](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html), [MySQL 잠금 조회](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

### 서비스에서 조회·차감·내역 저장을 묶는다

```java
// File: BasicPointSpendService.java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BasicPointSpendService {
    private final PointWalletRepository wallets;
    private final PointHistoryRepository histories;

    public BasicPointSpendService(PointWalletRepository wallets,
                                  PointHistoryRepository histories) {
        this.wallets = wallets;
        this.histories = histories;
    }

    @Transactional(isolation = Isolation.READ_COMMITTED)
    public SpendResult spend(long authenticatedEmployeeId, SpendCommand command) {
        PointWallet wallet = wallets.findByEmployeeIdForUpdate(authenticatedEmployeeId)
                .orElseThrow(WalletNotFoundException::new);
        wallet.spend(command.amount());
        PointHistory history = histories.save(PointHistory.spent(wallet, command));
        return history.toResult();
    }
}
```

조회한 지갑은 같은 영속성 컨텍스트에서 관리되므로 `wallets.save(wallet)` 없이도 잔액 변경이 반영된다. 새 내역은 `histories.save(...)`로 등록한다. 둘은 같은 DB·트랜잭션 매니저에 속해야 한다.

이 기본 서비스는 반복 요청에 기존 결과를 돌려주지는 않는다. 고유 제약 위반 시 전체 트랜잭션은 실패하고 차감도 취소되지만, 재요청을 성공 결과로 처리하는 업무 흐름은 10장에서 추가한다. 실제 사용 API에는 10장의 서비스를 연결한다.

`@UniqueConstraint`를 적는 것만으로 이미 운영 중인 테이블에 제약이 생긴다고 가정하지 않는다. 마이그레이션으로 실제 DB에 고유 인덱스, NOT NULL, `wallet_id`의 외래키, `balance >= 0` 등의 제약을 적용하고 검증한다. 자동 스키마 생성·수정 여부는 별도 설정이다.

<a id="part-9"></a>

## 9. 변경 감지, Flush, Commit의 관계

| 단계 | 하는 일 | 다른 트랜잭션에 확정되는가 |
|---|---|---|
| 엔티티 값 변경 | 메모리의 관리 객체 변경 | 아니오 |
| 변경 감지 | 관리 객체의 변경을 찾아 SQL에 반영할 준비 | 아니오 |
| flush | 영속성 컨텍스트의 변경을 SQL로 DB에 동기화 | 아니오 |
| commit | 트랜잭션을 성공적으로 확정 | 예 |
| rollback | 해당 DB 트랜잭션의 미확정 변경 취소 | 아니오 |

```text
SELECT ... FOR UPDATE → 락 획득
wallet.spend(3000)     → Java 객체 값 변경
flush                 → UPDATE 실행
COMMIT                → DB 변경 확정, 락 해제
```

보통 커밋 전에 flush하지만 특정 조회 실행 전에도 flush할 수 있다. `IDENTITY` ID 생성 때문에 새 엔티티의 INSERT가 `save()` 중 먼저 실행될 수도 있다. 코드에 적힌 `save` 호출 순서와 실제 SQL 순서를 동일하다고 가정하지 않는다.

`flush()` 또는 `saveAndFlush()`를 호출했다고 커밋된 것이 아니다. 뒤에서 실패하면 이미 실행된 UPDATE·INSERT도 같은 DB 트랜잭션 안에서는 롤백할 수 있고, flush만으로 락이 해제되지 않는다. 롤백은 DB 상태를 되돌리는 것이므로 실패한 트랜잭션에서 변경한 Java 객체를 그대로 재사용하지 않는다. [Hibernate flushing 설명](https://docs.hibernate.org/orm/6.6/userguide/html_single/#flushing)

이 예제에서는 서비스 안에서 조회하고 DTO를 반환해 경계를 명확히 한다. 웹 요청 전체에 영속성 컨텍스트가 남는 것을 피하는 설정 예시는 다음과 같다.

```yaml
spring:
  jpa:
    open-in-view: false
```

이 설정이 트랜잭션을 자동 생성하는 것은 아니다. 조회와 변경의 실제 경계는 서비스가 정한다.

<a id="part-10"></a>

## 10. 중복 요청 방지와 재시도

### 락과 멱등성은 역할이 다르다

```text
클라이언트 → 서버: 3,000 사용
서버: 차감과 내역 저장 COMMIT
서버 → 클라이언트: 성공 응답 유실
클라이언트 → 서버: 같은 사용 요청 재전송
```

락은 두 요청이 순서대로 수정하도록 할 뿐, 같은 구매의 재전송인지 구분하지 못한다. 같은 업무 요청은 같은 `requestId`를 유지하고, 새 업무에는 새 ID를 사용한다. 멱등성은 같은 요청을 반복해도 추가적인 업무 효과를 만들지 않는 성질이다.

예시의 중복 키 범위는 `(wallet_id, request_id)`다. UUID를 받아 저장하므로 문자열 대소문자 비교 차이를 피한다. 금액이 같은 새 구매까지 중복으로 판단하면 안 되므로 금액만으로 요청 ID를 만들지 않는다. [AWS 멱등성 설계](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

### 지갑 락을 획득한 뒤 중복 여부를 먼저 확인한다

```java
// File: PointSpendService.java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PointSpendService {
    private final PointWalletRepository wallets;
    private final PointHistoryRepository histories;

    public PointSpendService(PointWalletRepository wallets,
                             PointHistoryRepository histories) {
        this.wallets = wallets;
        this.histories = histories;
    }

    @Transactional(isolation = Isolation.READ_COMMITTED)
    public SpendResult spend(long authenticatedEmployeeId, SpendCommand command) {
        PointWallet wallet = wallets.findByEmployeeIdForUpdate(authenticatedEmployeeId)
                .orElseThrow(WalletNotFoundException::new);

        var previous = histories.findByWalletIdAndRequestId(wallet.getId(), command.requestId());
        if (previous.isPresent()) {
            previous.get().verifySameRequest(command);
            return previous.get().toResult();
        }

        wallet.spend(command.amount());
        PointHistory history = histories.save(PointHistory.spent(wallet, command));
        return history.toResult();
    }
}
```

이 서비스는 기존 트랜잭션이 없는 API 진입점에서 프록시를 통해 호출해 `READ_COMMITTED` 트랜잭션을 시작한다. 재시도 조정기를 사용하면 아래의 `NEVER` 설정으로 이 전제를 확인한다. 이미 열린 다른 격리 수준의 트랜잭션에 `REQUIRED`로 참여시키면 설정이 덮어써지지 않는다는 4장의 규칙을 적용해야 한다.

처리 규칙은 다음과 같다.

1. 같은 지갑의 사용 요청은 모두 동일한 잠금 규칙을 지킨다.
2. `requestId`와 차감·내역·결과를 같은 트랜잭션에 저장한다.
3. 중복 확인은 잔액 검사보다 먼저 한다. 이미 성공한 요청을 재전송했을 때 감소한 현재 잔액 때문에 실패하면 안 된다.
4. 재요청에는 최초 처리 때 저장한 `balanceAfter`를 반환한다. 그 뒤의 다른 거래가 바꾼 현재 잔액과 구분한다.
5. 같은 ID로 다른 금액을 보내면 `IdempotencyConflictException`으로 거절한다.

동시 중복 요청 B는 A의 지갑 락을 기다린다. A가 커밋한 뒤 B가 락을 얻으면, 이 예제의 `READ_COMMITTED` 조회는 A가 남긴 내역을 확인할 수 있다. A가 롤백했다면 차감과 처리 기록이 모두 없어 B가 처음부터 처리한다.

고유 제약은 잠금 규칙을 우회하는 다른 경로에 대해서도 DB의 중복 방지 역할을 한다. 제약 위반 예외를 같은 트랜잭션 안에서 잡고 성공 처리하지 않는다. 충돌 시 전체 트랜잭션이 끝난 뒤 새 읽기 경계에서 저장된 결과와 요청 내용을 확인한다.

실제 주문 결제라면 요청 키만으로 부족할 수 있다. 클라이언트가 같은 주문에 새 요청 키를 만들면 별도 거래로 보이기 때문이다. 주문 ID·사용 유형에도 업무상 고유 제약을 설계하고, 요청 본문의 주문·금액·수신자 등 모든 의미 있는 값을 비교한다. 이 예제는 지갑·요청 ID·금액 범위의 중복 처리이며 주문 모델은 포함하지 않는다.

내역이나 멱등성 키를 삭제하면 오래된 재요청을 새 요청으로 처리할 수 있다. 보존 기간, 재요청 허용 기간, 원거래 식별자의 정책을 함께 정한다.

### 재시도는 트랜잭션 바깥에서 실행한다

| 실패 상황 | 처리 |
|---|---|
| 잔액 부족·잘못된 금액·권한 오류 | 자동 재시도하지 않고 업무 오류 반환 |
| 같은 키에 다른 요청 내용 | 충돌 오류 반환 |
| 데드락 등 일시적 잠금 실패 | 롤백 완료 후 새 트랜잭션으로 제한적으로 재시도 |
| 네트워크 오류로 커밋 여부 불명확 | 같은 요청 키로 결과 확인·재요청 |

다음 코드는 별도 Spring 빈을 호출해 각 시도에 새 트랜잭션을 만든다. `NEVER`는 재시도 조정기가 이미 열린 트랜잭션 안에서 호출되는 실수를 막는다. 내부 `PointSpendService`의 `REQUIRED`는 매 시도 새 트랜잭션을 시작한다.

```java
// File: PointSpendRetryService.java
import java.util.concurrent.ThreadLocalRandom;
import org.springframework.dao.PessimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PointSpendRetryService {
    private static final int MAX_ATTEMPTS = 3;
    private final PointSpendService spending;

    public PointSpendRetryService(PointSpendService spending) {
        this.spending = spending;
    }

    @Transactional(propagation = Propagation.NEVER)
    public SpendResult spend(long employeeId, SpendCommand command) {
        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            try {
                return spending.spend(employeeId, command);
            } catch (PessimisticLockingFailureException failure) {
                if (attempt == MAX_ATTEMPTS) {
                    throw failure;
                }
                long delayMillis = ThreadLocalRandom.current().nextLong(25, 76)
                        * (1L << (attempt - 1));
                pause(delayMillis);
            }
        }
        throw new IllegalStateException("도달할 수 없는 재시도 상태");
    }

    private static void pause(long delayMillis) {
        try {
            Thread.sleep(delayMillis);
        } catch (InterruptedException interrupted) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("재시도가 중단되었습니다.", interrupted);
        }
    }
}
```

횟수와 지연은 설명용 값이다. 실제 DB·드라이버의 오류가 어떤 Spring 예외로 변환되는지 확인해 재시도 대상을 좁히고, 전체 요청 마감 시간도 적용한다. 위 코드는 모든 DB 오류나 커밋 결과 불명확 오류를 자동 재시도하지 않는다.

실패한 SQL 한 줄만 재실행하지 않고 **조회부터 전체 업무를 다시 실행**한다. `spending.spend()`의 프록시가 커밋·롤백을 끝낸 뒤 반환하거나 예외를 던지므로 대기 중에는 그 트랜잭션의 락·연결을 유지하지 않는다. 단, `Thread.sleep` 동안 요청 스레드는 점유한다. 높은 부하에서는 요청 수 제한이나 별도 스케줄링까지 고려한다. [MySQL 데드락 처리](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)

<a id="part-11"></a>

## 11. 짧은 트랜잭션과 자원 효율·동시성 검증

### 락을 오래 유지하지 않는다

```text
권장 경계:
입력 형식 검사
→ [트랜잭션: 지갑 잠금 → 중복 확인 → 잔액 검사 → 차감 → 내역 저장 → 커밋]
→ 외부 알림 처리
```

외부 알림 API 응답을 트랜잭션 안에서 기다리면 그 시간 동안 지갑 락과 DB 연결도 점유한다. 예를 들어 DB 작업 20ms, 외부 응답 2초라고 가정하면 외부 대기가 점유 시간을 크게 늘린다. 이는 측정 결과가 아닌 설명용 수치다.

잔액 검사처럼 동시 변경될 수 있는 상태 검사는 락 획득 후 수행한다. 시간을 줄이려고 잔액 차감과 내역 저장을 서로 다른 트랜잭션으로 나누지 않는다. 여러 지갑을 잠그는 이체라면 모든 경로에서 지갑 ID 오름차순 등 동일한 잠금 순서를 사용한다.

### 커밋 이후 알림과 Outbox

커밋 후 단순히 알림을 보내면, 커밋 직후 프로세스가 종료되어 알림이 누락될 수 있다. 반드시 전달해야 한다면 **차감·내역·보낼 이벤트를 같은 DB 트랜잭션에 저장**하고 별도 작업자가 이벤트를 전송한다.

```java
// Outbox를 적용할 때의 서비스 내부 구성 예시
// 실제 이벤트 엔티티·Repository·전송 작업자는 별도 구현한다.
wallet.spend(command.amount());
histories.save(PointHistory.spent(wallet, command));
outboxRepository.save(PointSpentEvent.pending(wallet.getId(), command.requestId()));
```

```text
업무 트랜잭션 커밋
→ 작업자가 pending 이벤트 확인
→ 외부 알림 API 호출
→ 성공 상태 기록
```

외부 전송은 성공했지만 성공 상태 저장 전에 작업자가 종료되면 재전송될 수 있다. Outbox만으로 외부 시스템의 정확히 한 번 처리를 보장하지 않는다. 이벤트 ID 기반 중복 처리, 제한된 재시도, 작업자 간 처리권 관리와 실패 관찰이 필요하다. [AWS Transactional Outbox 설명](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

### 커넥션 풀과 요청 수 제한

같은 지갑의 수정은 짧게 순서대로 처리하고, 서로 다른 지갑은 가능한 한 병렬로 처리한다. 전역 애플리케이션 락으로 모든 지갑을 한 줄로 세우지 않는다.

| 자원·설정 | 확인할 것 |
|---|---|
| DB 연결 | 풀 크기와 모든 서버 인스턴스의 연결 수 합계 |
| 연결 획득 대기 | 대기 시간 제한과 풀 고갈 여부 |
| DB 락 대기 | 같은 지갑에 몰린 요청 수, 잠금 유지 시간 |
| 서버 요청·대기열 | 무제한 적재 방지, 초과 요청의 명확한 오류 처리 |
| 재시도 | 제한 횟수, 총 마감 시간, 지연과 무작위 분산 |
| 인덱스 | 직원 ID·중복 키 조회가 필요한 행만 찾는지 |

연결 수를 늘리면 DB 처리량이 항상 증가하는 것은 아니다. 같은 행을 기다리는 연결만 많아질 수 있다. 부하 테스트로 조정한다. 로컬 세마포어를 사용하더라도 그것은 서버의 요청량을 제한하는 수단이며, 여러 서버가 공유하는 데이터의 정확성은 DB에서 보장한다. 연결을 얻기 전에 요청량을 제한하면 DB 연결을 보유한 대기를 줄일 수 있다. [HikariCP 풀 크기 설명](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)

### 실제 DB에서 검증할 시나리오

Mockito 테스트는 업무 분기 확인에 사용하고, DB 락·고유 제약·격리 수준은 운영과 같은 DB의 통합 테스트에서 확인한다. H2의 결과를 MySQL 락 동작의 증거로 사용하지 않는다.

| 시나리오 | 기대 결과 |
|---|---|
| 잔액 10,000, 서로 다른 키 100개로 각각 1,000 사용 | 재시도 예산 내 완료되는 조건에서 10건 성공, 잔액 0, 내역 10건 |
| 같은 요청 키로 1,000 사용을 100번 전송 | 실제 차감·내역 1건, 완료된 재요청은 같은 결과 |
| 같은 키에 다른 금액 | 충돌 오류, 추가 차감 없음 |
| 차감 후 내역 INSERT가 실패 | 차감도 롤백 |
| 커밋 후 응답 유실을 재현하고 같은 키 재전송 | 최초 결과 반환, 추가 차감 없음 |
| 여러 지갑에 요청 분산 | 지갑별 정합성 유지, 공유 자원 한도 내 병렬 처리 |
| 잠금 실패 유도 | 제한된 횟수의 새 트랜잭션 재시도, 최종 오류 관찰 가능 |

테스트의 실행 흐름은 다음과 같이 구성한다.

```text
1. 별도 트랜잭션으로 테스트 지갑 생성 후 커밋
2. 여러 작업 스레드를 시작 신호 앞에서 대기시킴
3. 신호를 보내 Spring 프록시의 사용 서비스를 동시에 호출
4. 각 작업이 독립 트랜잭션에서 끝나도록 기다림
5. 새 조회 트랜잭션에서 잔액·내역·요청 키를 검증
```

테스트 메서드의 `@Transactional`은 작업 스레드로 전파되지 않는다. 커밋되지 않은 테스트 초기 데이터는 작업 스레드에서 보이지 않을 수 있으므로 준비 데이터를 먼저 커밋한다. 스레드 수보다 큰 배리어를 제한된 스레드 풀에서 기다리게 만들어 테스트 자체를 교착시키지 않는다.

부하 중에는 처리량, p95·p99 응답 시간, 연결 획득 대기, 락 대기, 데드락·재시도 수, CPU·메모리를 함께 측정한다. 예상하지 못한 인프라 오류를 모두 잔액 부족으로 계산하지 않고 실패 원인을 분리한다.

최종 잔액은 다음 관계를 만족해야 한다.

```text
최종 잔액 = 초기 잔액 + 커밋된 지급·환불 합계 - 커밋된 사용·만료 합계
```

성공한 응답 수와 실제 거래 수는 중복 요청 때문에 다를 수 있다. 멱등성 테스트에서는 HTTP 응답 수와 별개로 **고유 업무 요청당 실제 반영 횟수**를 확인한다.

## 예제 적용 범위와 검증 기록

이 문서는 실행 애플리케이션을 배포한 기록이 아니라 코드 예시를 포함한 학습 문서다. 인증·HTTP 예외 응답·운영 마이그레이션·외부 알림 작업자는 프로젝트 요구사항에 맞춰 연결한다. 서로 다른 방식을 보여 주는 기본 서비스, 조건부 차감 서비스, 프로그램 방식 서비스, 최종 멱등성 서비스를 모두 같은 API에 연결하지 않는다.

2026-11-13 확인한 범위:

- `// File:`이 붙은 완전한 Java 예제 17개를 추출해 Java 17로 함께 컴파일했다. 메서드 일부·어노테이션 설명·Outbox 구성 조각은 이 대상에 포함하지 않았다.
- 컴파일에 사용한 라이브러리 조합은 Spring Framework 6.2.3 + Spring Data JPA 3.4.3 + Jakarta Persistence 3.1.0, 그리고 Spring Framework 7.0.8 + Spring Data JPA 4.1.0 + Jakarta Persistence 3.2.0이다.
- 두 조합에서 양수 금액, 잔액 부족, 독립 요청, 잔액이 0이 된 뒤의 기존 요청 재전송, 같은 키의 금액 변경 등을 포함한 도메인·서비스 검증 17건을 각각 실행해 통과했다. Repository 테스트 대역을 사용했으며 Spring 프록시·DB 동작 검증은 아니다.
- 11개 장의 목차 앵커, 코드 펜스, README와 문서의 상대 링크를 확인했다.
- 실제 MySQL의 락·롤백·고유 제약·부하 테스트는 실행하지 않았다. 11장의 표는 앞으로 실제 DB에서 수행할 검증 시나리오다. 컴파일과 테스트 대역 검증을 실제 동시성 보장의 증거로 간주하지 않는다.
