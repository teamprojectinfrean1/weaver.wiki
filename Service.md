프로젝트 서비스 로직에 관한 상세 페이지입니다.

- 진행 완료
  - Member
    - User
    - OAuthMember
  - Project
  - Task
  - Issue
  - Comment

- 진행
  - Notification
  - Chatting

# Member
<img width="653" alt="스크린샷 2024-04-30 오후 9 59 38" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/e3f80e8f-df28-4c99-9f40-f76ffba7d14c">

유저군을 관리하는 데이터베이스 테이블은 총 세 개로 OAuth 유저와 일반 로그인 유저, 그리고 이 둘을 대행하는 Member 테이블로 구성되어있습니다. <br>
외부 클라이언트는 내부 구조와 관계 없이 요청할 수 있어야 하기 때문에 Member 테이블이 두 유저를 대표합니다. <br>
<br>

Member 도메인은 두 유저군과 함께 일괄적으로 생성되어야합니다. 생성을 담당하는 팩토리 클래스를 통해 두 유저 타입에 맞춰 Member를 생성할 수 있습니다.

```java
    private Member createOauthUser(final OauthUser oauthMember) {
        Member member = Member.builder()
                .loginType(LoginType.OAUTH)
                .oauthMember(oauthMember)
                .isOnline(true)
                .build();
        return memberRepository.findByOauthMember(oauthMember)
                .orElseGet(() -> memberRepository.save(member));
    }
```

이 과정을 통해 Member라는 대행자를 구성했지만 이는 두 유저의 연관 관계를 대행할 뿐 User 클래스와 OAuthUser 클래스의 행동(닉네임 업데이트, 프로필 업데이트 ..)을 직접 할 수 없습니다.

```java
public interface UserOauthMember {

     ...
     ...
    void updateProfileImage(URL updatedImageUrlObject);
    void updateMemberUuid(UUID memberUuid);
    void updatePassword(String updatePassword);
    void updateNickname(final String nickname);
}



public class User extends BaseEntity implements UserOauthMember {
    ...
    ...
}

```

이는 User, OAuthUser가 UserOauthMember 인터페이스를 구현하여 해결할 수 있었습니다.

## HTTP Interface Client & OAuth 2.0 

프로젝트 진행 중 추가된 소셜 로그인 기능을 구현하기 위한 방법으로 Spring Security를 통한 구현과 HTTP Interface Client를 활용한 구현 두 가지를 고려했습니다. <br>
그 중 HTTP Interface Client를 선택하게 되었는데 그 이유는 다음과 같습니다.

- Security를 통해 구현할 경우 프레임워크에 종속적이다.
- 소셜 로그인 과정에서 OAuth 서버와 통신이 잦기 때문에 이벤트 기반으로 동작하는 HTTP Interface Client 특성과 잘맞다.
- 직접 제어하고 사용하기 때문에 유지 보수에 용이하다.

### 구현 과정

![스크린샷 2024-05-02 오후 9 19 44](https://github.com/teamprojectinfrean1/weaver/assets/86146128/48c3b05c-afc7-4d7c-99a6-d2bb8fea9268)

- AuthCodeRequestUrlProvider는 Auth Code를 발급할 URL을 제공하는 기능을 제공합니다. 이 때 추상화를 통해 다양한 OAuth 서버를 추가할 수 있습니다.
- 저희 서비스에서 지원하는 소셜 타입을 관리하기 위해 Enum 타입의 OauthServerType를 사용합니다.
- 사용자 입력에 따라 지정된 URL을 생성해 OAuth 서버로 리다이렉트 할 수 있습니다.

![스크린샷 2024-05-02 오후 9 20 29](https://github.com/teamprojectinfrean1/weaver/assets/86146128/28a50235-1fd8-4fb0-b39c-eb024da98c64)

- `fetch(String code)` 메서드는 위 과정을 통해 발급 받은 Auth Code를 통해 AccessToken을 발급하고, 해당 토큰을 통해 회원 정보를 조회합니다.

```java
public interface KakaoApiClient {

    @PostExchange(url = "https://kauth.kakao.com/oauth/token", contentType = APPLICATION_FORM_URLENCODED_VALUE)
    KakaoToken fetchToken(@RequestParam MultiValueMap<String, String> params);

    @GetExchange("https://kapi.kakao.com/v2/user/me")
    KakaoMemberResponse fetchMember(@RequestHeader(name = AUTHORIZATION) String bearerToken);
}
```

마지막으로 HTTP Interface Client를 사용해 OAuth 서버를 정의하고 해당 내용을 Bean에 등록하는 과정을 거칩니다.

```java
@Configuration
public class HttpInterfaceConfig {

    @Bean
    public KakaoApiClient kakaoApiClient() {
        return createHttpInterface(KakaoApiClient.class);
    }
       ...
       ...

    private <T> T createHttpInterface(Class<T> clazz) {
        WebClient webClient = WebClient.create();
        HttpServiceProxyFactory build = HttpServiceProxyFactory.builderFor(WebClientAdapter.create(webClient))
                .build();

        return build.createClient(clazz);
    }
}

```


# Project

<img width="325" alt="스크린샷 2024-04-30 오후 10 27 56" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/7a7b9d01-997c-4a82-86f7-35564a7ec7f1">


프로젝트와 멤버 도메인은 밀접한 관련이 있기 때문에 이를 효과적으로 관리하기 위해 `PROJECT_MEMBER` 테이블을 구성했습니다. <br>
이 테이블을 통해 해당 프로젝트를 구성하는 멤버 목록을 확인할 수 있고, 프로젝트마다 다르게 부여되는 권한 정보 역시 파악할 수 있습니다.

이와 대비되는 관계로 `project_tag`는 다수의 태그 목록이 있을 수 있지만 데이터베이스와 도메인의 괴리가 존재하기 때문에 `Set<String> tag`와 같은 형태로 구성할 수 없었고<br>
이를 해결 하기 위해 총 세 가지 방법을 고려할 수 있었습니다.

1. JPA @ElementCollection, @CollectionTable 사용
2. Tag를 관리하는 테이블 생성
3. 데이터 비정규화

먼저 JPA를 통한 Collection 값 타입 관리는 테이블을 생성해야한다는 점, 타뎃을 독립적으로 관리할 수 없기 때문에(쿼리, 영속화 ..) 제외되었습니다. <br>
다음으로 Tag를 관리하는 테이블(도메인) 생성은 `Project`뿐만 아니라 `Task`에서도 사용될 수 있기 때문에 적합하다 생각 되었지만 `tag`와 도메인의 관계를 고려했을때 예를 들어, 한 번의 `Project` 조회로 `Tag`를 가져올 수 없고 `join`을 해야한다는 점이 목적에 부합 하지않다고 생각되었습니다. <br>
결국 태그는 프로젝트 내에 포함되어 있는 항목이기 때문에 비정규화를 통해 구성하게 되었습니다.

# Task

<img width="310" alt="스크린샷 2024-05-01 오후 11 08 30" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/4b832383-b735-46cc-95e6-77f0583bce1e">



# Issue

<img width="393" alt="스크린샷 2024-05-01 오후 11 08 10" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/b1f88ffa-75fc-4a94-9a99-769aba84e062">

Issue는 프로젝트 내에서 가장 깊은 뎁스를 가지고 있는 도메인입니다. `Project - Task - Set<Issue> - Member` 의 형태로 볼 수 있는데,<br> 
이로 인해 조회 쿼리가 발생할 경우 데이터 수가 많아질수록 조회 시간이 길어질수밖에 없습니다. <br>
이를 사전에 방지하기 현재 두 가지 버전으로 구현하여 테스트를 진행하고있습니다.

1. Java8 CompletableFuture 비동기 조회
2. QueryDsl 사용

비동기 조회의 경우 위에 나열한 모든 뎁스를 거친다는 가정하에 진행되었습니다.

```java
먼저 Common Pool을 소비 하지않도록 Daemon pool을 생성하는 로직을 작성합니다.

	private Executor createDaemonThreadPool(int poolSize) {
		return Executors.newFixedThreadPool(poolSize, (Runnable r) -> {
			Thread t = new Thread(r);
			t.setDaemon(true);
			return t;
		});
	}

다음으로 특정 프로젝트를 가져온 후 비동기 탐색을 할 수 있게 로직을 작성합니다.

	private Stream<CompletableFuture<List<Issue>>> findIssueStream(final UUID projectId,
																   String status) {
		return projectRepository.findById(projectId).stream()
				.map(project -> CompletableFuture.supplyAsync(project::getTaskList,
						createDaemonThreadPool(project.getTaskList().size())))
				.map(future -> future.thenApplyAsync(tasks -> tasks.stream()
						.flatMap(task -> task.getIssuesAsync(task, createDaemonThreadPool(tasks.size())).stream())
						.filter(issue -> issue.getStatus().equals(Status.fromName(status)))
						.collect(Collectors.toList())));
	}

CompletableFuture가 제공하는 thenApplyAsync() 메서드는 supplyAsync() 메서드를 통해 가져온 결과 값을 이어서 사용할 수 있도록 합니다.
이 때 전체 taskList의 크기, taskList 안에 존재하는 taks의 크기에 맞춰 daemon pool을 생성해 사용하도록합니다.

비동기 조회는 @EntityGraph와 함께 사용하여 3개의 테이블에서 `left join with fetch join`이 발생되었고, 두 번의 추가 조회가 발생되었습니다.

```

다음은 QueryDsl을 통해 조건에 부합하는 Issue list를 반환하는 과정입니다.
```java
    @Override
    public Optional<List<Issue>> findIssueByProjectId(final UUID projectId, final String status) {
        BooleanExpression expression = qIssue.task.project.projectId.eq(projectId)
                .and(qIssue.status.eq(Status.fromName(status)));

        return Optional.ofNullable(jpaQueryFactory.selectFrom(qIssue)
                .where(expression)
                .fetch());
    }

이 방법은 QueryDsl을 통해 만들어진 QIssue 인스턴스를 통해 역순으로 진행되었습니다.

qIssue.task.project.projectId.eq(projectId)

위와 같이 연쇄 체이닝을 사용하지않는다면, 직접적으로 비교할 수 있는 방법이 없기 때문에 현재 총 2번의 쿼리가 발생되는것을 확인할 수 있었습니다.
(issue 1번, task 1번)
```

이 과정을 통해 얻을 수 있는 결론은 비동기를 적용하기 적합한 경우는 단순 조회보단 조회를 통한 연산이 필요한 경우라는것 <br>
그리고 QueryDsl을 사용하더라도 추가 조회 쿼리가 필요하다는것은 해당 도메인을 관리한 테이블이 필요하다는 신호라는것을 얻을 수 있습니다.

추후 리팩토링에 들어가면 Project, Task, Issue, Member 도메인을 관리하는 테이블 구조를 고려할 예정입니다.

# Comment

<img width="217" alt="스크린샷 2024-05-01 오후 11 09 00" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/1e82e4c1-2f68-4363-a963-e4ffb2f6e892">
