프로젝트 서비스 로직에 관한 상세 페이지입니다.

- 진행 완료
  - Member
    - User
    - OAuthMember
  - Project
  - Task
  - Issue
  - Comment
  - ProjectMember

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



# Comment

<img width="217" alt="스크린샷 2024-05-01 오후 11 09 00" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/1e82e4c1-2f68-4363-a963-e4ffb2f6e892">
