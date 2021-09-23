## Intro
<img src=https://user-images.githubusercontent.com/54801793/134545779-9bf21e0e-e039-41ba-a98b-13fff7f999b2.png> <img src=https://user-images.githubusercontent.com/54801793/134545500-94f32956-fa8e-48ed-adfb-e5211778fca1.png><br/>
- Github public repository에 push할 때 보안상 중요한 정보가 담긴 파일은 gitignore 처리해야 한다. 
  - 참고로 우리 프로젝트에서 백엔드 쪽 application-local-common.yml, application-dev-common.yml, application-prod-common.yml 파일에는 DB 정보와 JWT 토큰 인증 관련 비밀키가 담겨있고, 프론트 쪽 .env.local, .env.development, .env.production 파일에는 OAuth 키가 담겨 있다.
- 문제는 CI/CD 쪽에서 발생했다. develop 브랜치를 푸시할 때 당연히 있어야 동작하는 파일들이 깃허브 저장소에는 올라가지 않다 보니 Travis CI 관련해서 CI/CD 쪽에서 에러가 발생했고 자동 테스트와 자동 배포에 지장이 가게 되었다. 
  - 현업에서는 보통 오픈소스가 아닌 이상 Bitbucket, Github, Gitlab과 같은 깃 원격 저장소를 private하게 사용하므로 이러한 문제가 발생하지 않는다.
  - 하지만 우리 프로젝트는 오픈소스 프로젝트로 진행되고 있고 깃허브 저장소도 public으로 공개된다. 환경변수가 담긴 파일이 프로젝트 구동에 꼭 필요하지만 그렇다고  보안을 포기하고 public 저장소에 올릴 수는 없는 노릇이다. 
  - 자동배포를 포기하고 수동배포하는 방법도 있지만, 어떻게 구축해놓은 CI/CD인데 쉽게 포기하기는 싫었다.(그리고 CI/CD가 한 번 구축할 때 번거로워서 그렇지 제대로 구축해놓고 나면 그 뒤로 을매나 편한데..!!!🥶) 
## Solution
    - 찾아보니 Travis CI 쪽 CLI로 파일 또는 압축파일을 암호화해서 암호화한 파일을 깃허브 레퍼지토리 루트 디렉토리에 올리고 develop 브랜치에 푸시해서 CI/CD 될 때 복호화하고 압축해제하는 방법이 있었다. 아래의 공식 문서와 블로그 글의 도움을 많이 받았다.
      - [https://wellbell.tistory.com/224](https://wellbell.tistory.com/224)
      - [https://docs.travis-ci.com/user/encrypting-files/](https://docs.travis-ci.com/user/encrypting-files/)
    - 메인 노트북이 윈도우인데 윈도우에서 <br>
<img src=https://user-images.githubusercontent.com/54801793/134559089-321602d5-7428-4c27-99dd-55eba622b426.png>