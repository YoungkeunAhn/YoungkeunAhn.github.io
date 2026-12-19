---
title: "NestJS 개발자가 공부하는 Spring 파헤치기 — IoC·DI·AOP를 NestJS로 이해하기"
date: 2026-12-19 22:00:00 +0900
categories: [Spring, 기초]
tags: [spring, nestjs, ioc, di, aop]
mermaid: true
---

NestJS로 API를 만들어 온 입장에서 Spring Boot를 공부하기 시작했다.  
Spring을 예전에 공부한 적이 있었지만, 실무를 Node.js로 하면서 NestJS에 익숙해졌고 Spring과는 점점 멀어졌다. 그래서 다시 보니 새롭게 Spring을 배운다고 느껴질 정도였다.  
Spring을 알아가면서 느낀 건 NestJS랑 많이 닮았다는 것이다. Controller, Service, Repository, 데코레이터 등등 프레임워크가 많이 닮았구나 라는 생각이 들었다. 다만 비슷한 걸 Java에서는 다른 이름으로 부르다 보니 Spring 개념이 어렵다고 느껴졌다. 예를 들면 IoC, DI, AOP 같은 개념이었다. 그 개념들을 공부하면서 어떻게 느꼈는지, NestJS 개발자가 바라보는 Spring을 소개해보려고 한다.

> **세 줄 요약**
> - Bean은 Spring 컨테이너가 대신 만들어서 관리해주는 객체다. NestJS의 provider 인스턴스라고 보면 된다.
> - 서블릿은 Java에서 HTTP 요청을 다루는 표준 규격이고, Bean을 만들고 주입하는 건 서블릿이 아니라 컨테이너다.
> - NestJS 인터셉터와 이름이 같은 Spring 인터셉터는 동작이 다르고, 오히려 AOP가 NestJS 인터셉터에 더 가깝다.
{: .prompt-info }

## 0. 먼저 한눈에 보는 대응표

공부하면서 제일 도움이 됐던 건 NestJS에서 이미 아는 것과 짝을 지어보는 거였다.

| 개념 | NestJS | Spring |
|---|---|---|
| DI 컨테이너 | Nest IoC 컨테이너 (모듈 단위) | `ApplicationContext` |
| 컨테이너가 관리하는 객체 | provider | Bean |
| 등록 방법 | `@Module`의 `controllers`·`providers`에 직접 등록 | 컴포넌트 스캔으로 자동 등록 (`@Component` 계열) |
| 직접 만든 객체 등록 | custom provider (`useFactory`) | `@Configuration` + `@Bean` |
| `@` 표시 | 데코레이터 | 어노테이션 |
| HTTP 서버 | Node `http` 서버 (Express/Fastify) | 내장 Tomcat |
| 요청·응답 객체 | `req` / `res` | `HttpServletRequest` / `HttpServletResponse` |
| 라우팅 전 공통 처리 | Middleware | Filter |
| 인증·인가 | Guard | Spring Security, `preHandle`, `@PreAuthorize` |
| 변환·검증 | Pipe | 인자 바인딩 + `@Valid` |
| 핸들러 감싸기 | Interceptor | AOP `@Around` |
| 예외 처리 | Exception Filter | `@ControllerAdvice` |
| 요청 단위 저장소 | AsyncLocalStorage | ThreadLocal |

## 1. Bean

Bean과 IoC라는 용어를 처음 들었을 때, 감이 오지 않았다. 처음에는 Bean 객체라는 의미가 무슨 객체를 말하는 거지? 그리고 IoC는 제어의 역전이라고 하는데 `도대체 어떤 느낌이야....` 라는 생각이 먼저 들었다.

공부를 해보니까 JS에서는 객체를 Object 개념으로 이해하고 있어서 Bean 객체를 바라보는 관점이 이상했다. Object의 느낌은 데이터 유형에 가깝고 데이터들을 Object라고 부르기 때문이다. 그러면 Bean은 뭐가 중요하길래 이렇게 중요하게 설명하는 거지? 라는 의문이 들었다.

알고 보니 Java의 객체는 Class로 만든 인스턴스에 가까운 개념이었다. (JS에서도 `new`로 만든 클래스 인스턴스는 객체지만, 평소 Object를 데이터 묶음으로 쓰다 보니 감이 달랐던 것이다.) 그리고 **Bean은 그런 인스턴스 중에서 Spring 컨테이너(`ApplicationContext`)가 생성부터 소멸까지 관리하는 객체**를 말한다. Service, Repository는 물론이고 DB 연결(`DataSource`) 같은 설정 객체도 모두 Bean이다. NestJS로 치면 DI 컨테이너가 들고 있는 provider 인스턴스가 Bean이다.

그러면 2가지가 이해가 된다.
- Java에서 객체는 클래스로 만든 인스턴스를 의미하는 것과 가깝다.
- Bean이 중요한 건 내가 `new` 하지 않아도 Spring이 대신 만들어서 관리해주는 객체이기 때문이다.

> **실무에서 주의할 점**  
> Bean은 기본이 싱글톤이라 앱 전체에서 인스턴스 하나를 같이 쓴다. NestJS provider도 기본은 싱글톤인데, 차이는 스레드다. Node는 스레드 하나로 이벤트 루프를 돌지만, Tomcat은 요청마다 스레드를 따로 쓴다. 그래서 싱글톤 Bean에 바뀌는 값을 필드로 들고 있으면 여러 스레드가 동시에 건드려서 값이 꼬일 수 있다. Bean은 상태 없이 만드는 게 기본이다.
{: .prompt-warning }

참고: [Spring — The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html) · [NestJS — Providers](https://docs.nestjs.com/providers)

## 2. 서블릿 (Servlet)

Java Spring에서는 서블릿(Servlet) 또한 정말 중요한 개념이다. 처음에는 서블릿이 Bean을 만들고 의존성을 주입하는 줄 알았는데, 그건 아니었다.

**서블릿은 Java 서버 안에서 HTTP 요청·응답을 다루는 표준 인터페이스다.** HTTP 자체는 언어와 상관없는 표준이라 브라우저는 서버가 어떤 언어든 HTTP로 통신하고, Java 서버 쪽에서 그 요청을 받아 처리하는 규격이 서블릿인 것이다. NestJS로 치면 `HttpServletRequest`/`HttpServletResponse`는 Express의 `req`/`res`, Tomcat은 Node의 `http` 서버라고 보면 된다.

Spring MVC에서는 `DispatcherServlet`이라는 서블릿 하나가 모든 요청을 받아서 알맞은 Controller로 나눠준다. 그리고 Bean을 만들고 의존성을 주입하는 건 서블릿이 아니라 Spring 컨테이너가 한다. 그림으로 보면 이런 관계다.

```mermaid
flowchart LR
    client["브라우저 / 클라이언트"] -->|"HTTP 요청"| filter
    subgraph tomcat["내장 Tomcat"]
        filter["Filter 체인"] --> ds["DispatcherServlet"]
    end
    subgraph ctx["ApplicationContext (IoC 컨테이너)"]
        controller["UserController"] --> service["UserService"] --> repo["UserRepository"]
    end
    ds -->|"알맞은 Controller 호출"| controller
```

앱이 시작될 때 `@SpringBootApplication`이 있는 패키지 아래를 컴포넌트 스캔해서 어노테이션(`@Controller`, `@Service`, `@Repository`)이 붙은 클래스를 Bean으로 등록하고, 생성하면서 의존성을 주입해준다. 재밌는 건 `DispatcherServlet`도 컨테이너가 관리하는 Bean 중 하나라는 점이다.

<!-- 캡처 넣을 곳: 앱 시작 로그 (Tomcat started on port 8080 …) 또는 /actuator/beans 결과 -->

### 의존성 주입(DI)

의존성을 주입한다는 것도 좀 어렵게 느껴졌는데 간단하게 말하면, 다른 Class의 객체, 메서드들을 사용할 때 원래는 `new`로 생성한 뒤에 호출해야 되는데, **생성자 매개변수에 필요한 Class를 적어두면 Spring이 그 타입의 Bean을 찾아서 넣어주기 때문에 `new`를 따로 하지 않아도 사용할 수 있다**는 것이다.

같은 기능을 NestJS와 Spring으로 나란히 써보면 바로 느낌이 온다.

**NestJS**

```ts
@Controller('users')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.userService.findOne(id);
  }
}

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User) private readonly userRepository: Repository<User>,
  ) {}

  async findOne(id: number) {
    const user = await this.userRepository.findOneBy({ id });
    if (!user) throw new NotFoundException();
    return user;
  }
}

// 모듈에 직접 등록해야 Nest가 안다
@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UserController],
  providers: [UserService],
})
export class UserModule {}
```

**Spring**

```java
@SpringBootApplication // 이 클래스가 있는 패키지 아래를 컴포넌트 스캔한다
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@RestController
@RequestMapping("/users")
public class UserController {
    private final UserService userService;

    // 생성자가 하나면 @Autowired 없이도 주입된다
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public UserResponse findOne(@PathVariable Long id) {
        return userService.findOne(id);
    }
}

@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Transactional(readOnly = true)
    public UserResponse findOne(Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new UserNotFoundException(id));
        return UserResponse.from(user);
    }
}

public interface UserRepository extends JpaRepository<User, Long> {}
```

NestJS에서 다시 이해해보자면, `module.ts` 파일에 controller와 provider를 등록하고, Controller 생성자에 Service를 적어두면 Nest가 넣어주는 방식이다. 이걸 생각해보면 Spring의 느낌을 바로 이해할 수 있었다. 차이가 있다면 NestJS는 모듈에 직접 등록하고 `exports`/`imports`로 모듈끼리 나누는 반면, Spring은 컴포넌트 스캔으로 자동 등록되고 컨테이너 하나를 앱 전체가 같이 쓴다는 점이다.

여기서 헷갈렸던 게 하나 더 있었다. **이 주입은 요청이 올 때마다가 아니라 앱이 시작될 때 한 번 일어난다.** 요청마다 일어나는 건 `@PathVariable`, `@RequestBody` 같은 메서드 인자 바인딩이고, 이건 DI와는 다른 개념이다. NestJS로 치면 생성자 주입이 DI이고 `@Param()`, `@Body()`가 인자 바인딩인 것과 같다.

```mermaid
flowchart LR
    subgraph boot["앱 시작 시 (한 번)"]
        b1["컴포넌트 스캔"] --> b2["Bean 생성"] --> b3["생성자 주입 (DI)"] --> b4["AOP 프록시 적용"]
    end
    subgraph req["요청마다"]
        r1["DispatcherServlet"] --> r2["인자 바인딩 (@PathVariable 등)"] --> r3["Controller 메서드 실행"]
    end
    boot --> req
```

그리고 주입을 받으려면 받는 쪽도 Bean이어야 한다. 내가 직접 `new`로 만든 객체에는 주입이 일어나지 않는다.

> **실무에서 주의할 점**  
> Spring에서는 필드에 `@Autowired`를 붙이는 방식보다 생성자 주입을 권장한다. 필드를 `final`로 둘 수 있고, 필요한 의존성이 빠지면 객체 자체를 만들 수 없어서 실수가 바로 드러난다. 테스트에서도 `new UserService(가짜Repository)`처럼 바로 만들 수 있다. NestJS가 생성자 주입만 쓰는 것과 같은 방향이다.
{: .prompt-warning }

### 데코레이터 vs 어노테이션

NestJS에서는 `@`를 데코레이터라고 하는데 Spring에서는 어노테이션이라고 한다. 비슷해 보이지만 TS 데코레이터는 클래스가 정의될 때 실행되는 함수이고, **Java 어노테이션은 그 자체로는 아무 동작도 하지 않는 표시(메타데이터)**다. 컨테이너가 그 표시를 읽어서 Bean으로 등록하는 식이다.

참고: [Spring — DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html) · [Spring — Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) · [NestJS — Modules](https://docs.nestjs.com/modules)

## 3. IoC와 DI

IoC는 여전히 용어가 추상적인 느낌이 강하다. 제어의 역전이라는 게 내가 `new`로 생성하지 않고 프레임워크가 객체를 생성하고 관리한다는 개념인데, 너무 어려운 용어로 설명하는 느낌이라서 처음에 이해하기가 난해했다.

조금 더 넓게 보면 **흐름의 제어권이 내 코드가 아니라 프레임워크에 있다**는 뜻이다. 내가 Controller 메서드를 직접 부르지 않아도 요청이 오면 프레임워크가 불러주는 것도 IoC다. 위의 컨테이너 설명처럼 이해하면 정말 쉽다.

DI는 IoC를 구현하는 방법 중 하나로, 컨테이너가 만든 객체를 다른 controller, service에 주입하여 메서드들을 사용할 수 있게 해준다는 개념이다. 이렇게 하는 이유는 코드로 보면 바로 보인다.

```java
// DI 없이: UserService가 특정 구현체에 묶여 있다
public class UserService {
    private final UserRepository userRepository = new JpaUserRepository();
}

// DI: 무엇을 받을지는 밖에서 정한다
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// 덕분에 테스트에서는 진짜 DB 대신 가짜를 넣을 수 있다
UserService service = new UserService(mock(UserRepository.class));
```

클래스끼리 직접 `new`로 묶이지 않으니 결합도가 낮아지고, 테스트할 때 진짜 객체 대신 mock을 바꿔 끼우기 쉬워진다. NestJS 테스트에서 `Test.createTestingModule`에 `useValue`로 가짜 provider를 넣던 것과 같은 이유다.

## 4. AOP

이 부분을 이해하기 위해서는 NestJS와 Spring의 요청 흐름을 확인할 필요가 있다.

- **NestJS**: 사용자 요청 → 미들웨어 → 가드 → 인터셉터(앞) → 파이프 → 컨트롤러 메서드 → 인터셉터(뒤) → (예외가 나면 예외 필터) → 응답
- **Spring**: 사용자 요청 → Tomcat(스레드 풀에서 스레드 배정) → 필터 → `DispatcherServlet` → 인터셉터(`preHandle`) → 인자 바인딩·검증(`@Valid`) → 컨트롤러 메서드 → 인터셉터(`postHandle`) → 응답. 예외는 `@ControllerAdvice`가 처리한다.

나란히 놓고 비슷한 역할끼리 점선으로 이어보면 이렇다.

```mermaid
flowchart LR
    subgraph nest["NestJS"]
        direction TB
        n1["Middleware"] --> n2["Guard"] --> n3["Interceptor (앞)"] --> n4["Pipe"] --> n5["Controller"] --> n6["Interceptor (뒤)"] --> n7["Exception Filter"]
    end
    subgraph spring["Spring MVC"]
        direction TB
        s1["Filter"] --> s2["DispatcherServlet"] --> s3["preHandle"] --> s4["인자 바인딩 + @Valid"] --> s5["Controller"] --> s6["postHandle"] --> s7["@ControllerAdvice"]
    end
    n1 -.- s1
    n2 -.- s3
    n4 -.- s4
    n5 -.- s5
    n7 -.- s7
```

NestJS에서 가드는 인증·권한 확인, 인터셉터 앞에서는 로그 기록, 파이프에서는 Validation, 인터셉터 뒤에서는 응답 처리를 하는 방식이라고 생각하면 된다. Spring은 이렇게 대응된다.

- **필터**는 Tomcat 안에서 Controller를 찾기 전에 돌기 때문에 NestJS의 미들웨어에 가깝다.
- **가드**에 해당하는 건 Spring Security의 인가나 인터셉터 `preHandle`, `@PreAuthorize`다. 다만 Spring Security는 인증을 필터 체인에서 처리하기 때문에, Security 맥락에서는 필터에서 인증을 한다고 보면 된다.
- **파이프**에 해당하는 건 인자 바인딩과 `@Valid` 검증이다.
- **인터셉터**는 이름은 같지만 동작이 다르다. NestJS 인터셉터는 컨트롤러 메서드를 감싸서 반환값을 바꾸거나 예외를 잡을 수 있는데, Spring 인터셉터는 앞(`preHandle`)과 뒤(`postHandle`)에 따로 불리는 콜백일 뿐이다.

오히려 **NestJS 인터셉터에 더 가까운 것이 AOP**다. AOP는 요청 흐름의 한 단계가 아니라, Controller뿐 아니라 모든 Bean의 메서드 바깥을 감싸는 Wrapper(프록시)라고 생각하면 된다. 메서드 앞뒤로 로그, 트랜잭션, 캐시, 권한 확인 같은 공통 로직을 끼워 넣는 방식이고, `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`가 모두 AOP로 동작한다.

실행 시간을 찍는 코드를 나란히 놓으면 둘이 얼마나 닮았는지 보인다.

**NestJS 인터셉터**

```ts
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const start = Date.now();
    return next
      .handle() // 실제 핸들러 실행
      .pipe(tap(() => console.log(`${Date.now() - start}ms`)));
  }
}
```

**Spring AOP `@Around`**

```java
@Slf4j
@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* com.example..service..*(..))")
    public Object logTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return joinPoint.proceed(); // 실제 메서드 실행
        } finally {
            log.info("{} {}ms", joinPoint.getSignature(), System.currentTimeMillis() - start);
        }
    }
}
```

`next.handle()`과 `joinPoint.proceed()`가 같은 자리다. 차이는 NestJS 인터셉터는 컨트롤러 핸들러에만 걸리고, AOP는 Service든 Repository든 Bean이면 어디든 걸 수 있다는 점이다.

`@Transactional`이 붙은 Service를 Controller가 부르면 실제로는 이렇게 프록시를 거친다.

```mermaid
sequenceDiagram
    participant C as UserController
    participant P as UserService 프록시
    participant T as UserService 실제 객체
    C->>P: findOne(id)
    P->>P: 트랜잭션 시작
    P->>T: findOne(id)
    T-->>P: 결과
    P->>P: 커밋 또는 롤백
    P-->>C: 결과
```

<!-- 캡처 넣을 곳: UserService 메서드에 브레이크포인트를 걸었을 때 디버거 콜스택 (DispatcherServlet → …$$SpringCGLIB$$… → UserService) -->

> **실무에서 주의할 점**  
> 프록시는 바깥에서 들어오는 호출만 가로챈다. 그래서 같은 클래스 안에서 `this.save()`처럼 부르면 프록시를 거치지 않아 `@Transactional`이 적용되지 않는다.
>
> ```java
> @Service
> public class OrderService {
>     public void placeOrder(Order order) {
>         this.save(order); // 프록시를 거치지 않음 → 트랜잭션 없음
>     }
>
>     @Transactional
>     public void save(Order order) { /* ... */ }
> }
> ```
>
> 그리고 `@RestController`에서는 `postHandle` 시점에 응답 본문이 이미 써져서 바꿀 수 없다. NestJS 인터셉터처럼 응답을 감싸서 바꾸고 싶으면 `ResponseBodyAdvice`나 AOP를 쓴다.
{: .prompt-warning }

참고: [Spring — AOP](https://docs.spring.io/spring-framework/reference/core/aop.html) · [Spring — Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html) · [Spring — Interception](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html) · [NestJS — Request lifecycle](https://docs.nestjs.com/faq/request-lifecycle) · [NestJS — Interceptors](https://docs.nestjs.com/interceptors)

## 마치며

이렇게 Spring에서 중요한 기초 개념들을 NestJS 개발자 시점으로 톺아봤다. 정리해보면 개념 자체는 거의 같고, 다른 건 이름과 "누가 등록하느냐(직접 등록 vs 컴포넌트 스캔)", 그리고 "스레드 하나냐 여러 개냐"였다.

조금 더 깊게 들어가보고 Spring에 대해서 더 공부하면서 어떤 것들이 장점이 있는지 더 배워볼 예정이다. 다음 글에서는 이번에 계속 걸렸던 **스레드 모델(이벤트 루프 vs 요청마다 스레드)**을 NestJS와 비교해볼 생각이다.
