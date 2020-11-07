## 요약
- CI 환경 구축을 위해서 GitHub Actions 스크립트에 npm run test 추가 시도
- fork된 개인계정 Repo에서 PR을 보냈을 때, 환경변수를 사용하지 못하는 문제가 발생
- Encrypted Secrets와 pull_request_target 트리거를 이용하여 해결

## 문제상황

### GitHub Actions CI에서 환경변수 사용하기
- GitHub Actions에서 프로젝트와 테스트의 정상 구동을 위해서 환경변수 설정이 필요하다. 
- .env 파일은 소스코드와 같이 업로드 되지 않기 때문에 GitHub Actions CI 환경에서 환경변수를 사용할 방법이 필요하다. 

### Forked Repository에서 보낸 PR에서도 환경변수 사용하기
- GitHub Actions는 PR을 통해서 source -> target 방향으로 코드를 merge 할 때, source의 GitHub Actions 스크립트 파일(.yml)을 사용한다. 
- 오픈소스 프로젝트의 경우, 제3자가 fork 해서 보낸 PR의 스크립트가 Encrypted Secrets를 접근할 수 있다면 값의 유출 가능성이 존재한다.
  - DB에 접근할 수 있는 HOST, USER, PASSWORD 정보
  - Oauth를 위해 필요한 Client ID, Client Secret 정보
- 위 이유 때문에 GitHub는 Forked Repo에서 Public Repo로 보내는 PR의 경우 secrets 환경변수의 접근을 허용하지 않는다. 
- 우리 팀은 개인 Repo의 feature 브랜치에서 공동 Repo의 develop 브랜치로 PR을 보내는데, 이때 CI의 구동이 불가능하다. 

## 해결과정
이미 build와 lint에 대해서 GitHub Actions를 통한 CI 환경이 갖추어진 상황에서, Backend API가 완성됨에 따라서 작성된 endpoint 테스트에 대한 test CI를 추가할 필요성이 생겼다. 최초에 backend.yml 파일에 npm run test 스크립트를 추가한 이후 아래와 같은 오류가 발생했다. 

![CI_error](https://i.imgur.com/uKMUvdW.png)

Backend에서는 현재 GitHub Oauth 로그인을 위해서 Client ID와 Client Secret을 사용하고 있다. 외부에 노출되면 안되는 값이기 때문에 .env 파일로 로컬에서 관리하고 process.env 로 접근하고 있다. GitHub Actions는 나의 로컬 컴퓨터가 아니고, GitHub가 제공한 환경에서 구동되고 이 환경에는 .env 파일과 그 안의 환경변수들이 없기 때문에 문제가 발생한 것이라고 파악했다. 

최초에는 GitHub Actions에 환경변수를 제공해주는 방법을 찾아보았다. 간단한 검색을 통해서 [GitHub Documenation](https://docs.github.com/en/free-pro-team@latest/actions/reference/environment-variables)에서 환경변수를 제공하는 법을 찾아낼 수 있었다. 

![env_var_docs](https://i.imgur.com/xtIAzQr.png)

위와 같이 스크립트 파일 안의 run 명령어 밑에 env 키워드를 통해서 환경변수를 추가해줄 수 있다고 나와있었다. 하지만 환경변수를 backend.yml 파일에 string 값으로 적어줄 경우 public repository이기 때문에 환경변수가 노출될 것이다. 따라서 .env 파일와 유사한 방식으로 환경변수를 제공해 줄 방법이 필요했다. 

추가적인 검색을 통해서 Repository 단위로 [비밀 환경변수를 설정하는 방법](https://docs.github.com/en/free-pro-team@latest/actions/reference/encrypted-secrets)을 찾아냈다. Repository의 Settings 탭에서 Secrets를 설정해서 string이 아닌 변수값으로 환경변수를 제공해 줄 수 있는 방법이었다. 

![repo_secrets](https://i.imgur.com/Hl1K913.png)

위와 같이 부스트캠프 Repository에 Secret 값을 지정해주고, .env 파일의 값들을 Secret으로 옮겨서 넣었다.

![backend_ci_script](https://i.imgur.com/CVsgWnN.png)

backend.yml 파일도 secrets 값을 이용하도록 스크립트를 바꾸어 주었다. 

![]()


