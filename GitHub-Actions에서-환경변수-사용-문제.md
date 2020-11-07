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

