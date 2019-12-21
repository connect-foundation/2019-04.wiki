프로젝트의 특성에 맞게 branch와 CI/CD 전략을 세웠습니다.

## cocode git flow
![cocode git flow](https://user-images.githubusercontent.com/30258523/68757488-59620300-064f-11ea-8182-252b37c25e82.png)


## CI/CD flow
![CI/CD flow](https://user-images.githubusercontent.com/30258523/69030963-4e76ec00-0a1c-11ea-8a1b-324c2b1aaf6e.png)


1. 개발자가 작업을 수행하고 PR을 보냅니다.
2. Travis CI server에 CI/CD 요청을 보냅니다.
3. 빌드와 테스트가 성공적으로 수행되면 Docker Hub에 새로운 image를 배포합니다.
4. 실제 가동 중인 서버에서 새로 배포된 docker image를 pull 받고 배포를 마무리 합니다.
