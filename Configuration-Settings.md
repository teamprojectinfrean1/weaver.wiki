# Security

전반적인 필터, CORS, USER는 스프링 시큐리티를 사용하여 관리하고있습니다.

사용자 인증을 위해 `UserDetails` 인터페이스를 구현하고 있는데, 직접 도메인에 구현하는것은 불필요한 필드 생성을 유발하게 되므로

PrincipalDetails Class를 구성하고 일반 유저와 소셜 유저를 관리하는 Member 도메인을 포함하는것으로 대체하고있습니다.

위 과정을 통해 시큐리티는 해당 유저가 어떤 타입의 유저인지 구분할 필요 없이 인증 객체들을 캡슐화할 수 있습니다.

```java
@Service
@AllArgsConstructor
public class PrincipalDetailService implements UserDetailsService {

    private final MemberRepository userOauthMemberRepository;

    @Override
    public PrincipalDetails loadUserByUsername(final String username) throws UsernameNotFoundException {
        Member member = userOauthMemberRepository.findById(UUID.fromString(username))
                .orElseThrow(() -> new UserNotFoundException(ErrorCode.USER_NOT_FOUND,
                        ErrorCode.USER_NOT_FOUND.getMessage()));
        return new PrincipalDetails(member);
    }
}
```

# Jwt

JwtAuthenticationFilter, JwtAuthenticationEntryPoint, JwtTokenProvider로 구성되어있습니다.

## JwtAuthenticationFilter

- 해당 필터는 `springframework.web.filter`에서 제공하는 `OncePerRequestFilter`를 상속 받아 구현되어있습니다.
- HttpServletRequest를 통해 요청 헤더에서 토큰을 꺼내고 유효성 검사를 실시할 수 있습니다.
- 토큰의 무결성이 보장된다면 Authentication 객체를 통해 Security Context에 저장합니다.

## JwtAuthenticationEntryPoint

- 필터를 통해 유효성 검사를 통과하지 못한 개체들은 해당 핸들러를 거쳐 예외를 발생 시킵니다.
- 스프링 시큐리티와 연동되어 사용됩니다.

## JwtTokenProvider

- 액세스 토큰 및 리프래쉬 토큰을 생성, 검증, 파싱하는 로직을 담당하고있습니다.

# Swagger

- 효과적인 API 문서 관리를 위해 Spring Docs와 Swagger UI를 사용합니다.

스프링 부트 3.x 버전은 아래 라이브러리를 gradle에 주입하여 사용할 수 있습니다.
```java
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.0.4'
```

# Exception

`MethodArgumentNotValidException`, `BindException` 등 컨트롤러까지 올라오는 예외를 관리하기 위해 GlobalExceptionHandler를 구성하고있습니다. <br>
해당 핸들러는 `@RestControllerAdvice`를 사용하여 구현되었습니다.

이 핸들러에 RuntimeException을 상속 받은 BusinessException을 정의하는 과정을 통해 프로젝트 내에서 직접 정의한 Error Code 및 Error Response를 공통적으로 관리할 수 있습니다.

![스크린샷 2024-05-02 오후 10 45 49](https://github.com/teamprojectinfrean1/weaver/assets/86146128/bc781fcb-e3a6-467a-ba1a-757517242976)


# Common Response

클라이언트에게 일괄적인 응답 형태를 제공하기 위해 사용되는 유틸로 추상 클래스로 정의된 `DefaultResponse` 를 기준으로 Data와 Message를 전달 할 수 있습니다.

![스크린샷 2024-05-02 오후 10 48 41](https://github.com/teamprojectinfrean1/weaver/assets/86146128/e2825931-3002-4cc9-883a-e7f5b74c85f3)

```java
	@Logger
	@Operation(summary = "사용자 한 명 조회", description = "사용자 한명을 조회")
	@GetMapping("/{uuid}")
	public ResponseEntity<DataResponse<ResponseGetMember>> getMember(@PathVariable("uuid") UUID uuid) {
		ResponseGetMember responseGetMember = memberService.getMember(uuid);
		return ResponseEntity.ok().body(DataResponse.of(HttpStatus.OK, "UUID로 회원 조회 성공", responseGetMember, true));
	}
```

# AOP

스프링부트에서 제공하는 `org.springframework.web.context.request`를 사용하여 RequestAttributes 개체의 형태로 웹 요청을 파싱하고 이를 통해 클라이언트 요청을 추적하는 logger를 생성합니다. 요청을 추적하는 단계는 총 세 가지로 다음과 같습니다.

1. WAS를 통해 넘어온 요청자의 IP, 요청 메서드, 요청 URI, 요청 Args 추적
2. (1) 과정을 통한 성공 결과 제공
3. (1) 과정을 통한 예외 결과 제공

```java
@Slf4j
@Aspect
@Component
public class LoggingAspect {

    private final String ANNOTATION_LOGGER_TARGET = "@annotation(com.task.weaver.common.aop.annotation.Logger)";

    @Before(ANNOTATION_LOGGER_TARGET)
    public void loggingBefore(JoinPoint joinPoint) {
        HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
        log.info("## REQUEST [{}] {} {}, Payload: {}", request.getRemoteAddr(), request.getMethod(), request.getRequestURI(), getPayload(joinPoint));
    }

    @AfterReturning(value = ANNOTATION_LOGGER_TARGET, returning = "result")
    public void afterReturn(Object result) {
        HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
        log.info("## RESPONSE [{}] {} {}, Result: {}", request.getRemoteAddr(), request.getMethod(), request.getRequestURI(), result.toString());
    }

    @AfterThrowing(value = ANNOTATION_LOGGER_TARGET, throwing = "e")
    public void loggingAfterThrowing(Exception e) {
        HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
        log.info("## RESPONSE [{}] {} {}, Exception: {}", request.getRemoteAddr(), request.getMethod(), request.getRequestURI(), e.toString());
    }

    private String getPayload(JoinPoint joinPoint) {
        return Arrays.stream(joinPoint.getArgs())
                .map(Object::toString)
                .collect(Collectors.joining(", "));
    }
}
```

# Redis

레디스를 통해 저장되는 항목은 현재 두 가지로 JWT의 리프래쉬 토큰과 Email 인증 과정에 필요한 난수를 관리하고있습니다. <br>

그 중 리프래쉬 토큰은 사용에 용이함을 위해 토큰 자체로 검색할 수 있도록 `@Indexed`를 사용합니다.

```java
	@Indexed
	private final String refreshToken;
```

이 때 @Indexed로 생성된 보조 인덱스는 해당 데이터의 TTL이 만료 되어도 캐쉬에 잔류하기 때문에 @EnableRedisRepositories 설정을 사용하여 불필요한 메모리 낭비를 방지합니다.

```java
@Configuration
@EnableRedisRepositories(enableKeyspaceEvents = RedisKeyValueAdapter.EnableKeyspaceEvents.ON_STARTUP)
public class RedisConfig {
```


