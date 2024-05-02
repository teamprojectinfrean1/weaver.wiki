# 인프라 아키텍처

> Github Action과 Docker를 중심으로 버전 관리를 진행하고 있습니다. <br>
> AWS EC2 프리티어를 사용중이기 때문에 한정된 자원으로 Product 관리를 하기 위해 <br> 이미지 파일은 S3, 데이터 저장은 RDS, 데이터 조회가 잦은 항목은 Redis를 사용해 관리합니다. <br>
> EC2 내에서 Nginx를 전역적으로 사용하여 리버스 프록시를 통해 두 개의 컨테이너를 운영할 예정입니다.

<img width="1366" alt="스크린샷 2024-04-29 오후 10 05 18" src="https://github.com/teamprojectinfrean1/weaver/assets/86146128/3b50ff6c-c986-4ad7-91d6-a537c9a9ca2b">

Github를 사용해 프로젝트를 관리하고 `dev, main` 브랜치는 각각 CI/CD에 사용하고있습니다. <br>

- 프로젝트 구성원이 개인 브랜치에서 작업을 완료하고 `dev`에 반영할 경우 Github Action에 정의한 CI 로직이 활성화되어 테스트를 진행합니다.<br> 이 과정에서 테스트용 Redis, MariaDB가 구축되고 테스트 코드가 동작됩니다.

- CI를 통해 검증된 서비스를 `main` 브랜치에 반영할 경우 CD 로직을 통해 프로젝트 파일을 `.jar` 파일로 빌드한 후 Docker Hub에 반영합니다.
- Docker Hub에 반영된 파일은 AWS EC2 인스턴스에서 Pull 되어 새로운 버전의 Spring boot가 활성화됩니다.