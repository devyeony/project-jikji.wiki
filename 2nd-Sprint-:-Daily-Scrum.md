## ✨ Day 22 : 2021년 8월 23일

#### 📌 강민서

- 어제 한 일
  - 오후 8시 Google Meet 첫번째 스프린트 회고 회의
  - 리액트 클론코딩 끝냄
- 오늘 할 일
  - React.js 작업 환경 준비하기(폴더 구조, 라이브러리 등 알아보기)
  - 구조 분해 할당, 화살표 함수 내용 꼭! 알아보기
  - JS 비기너 강의 object 1개는 필수로 다 듣기

## ✨ Day 23 : 2021년 8월 24일

#### 📌 강민서

- 어제 한 일
  - 구조 분해 할당, 화살표 함수 내용 알아보기
    - 알아봤는데 기초가 부족해서 어려움.. 나중에 한번 더 보기
  - JS 비기너 number object, String object 관련 강의 듣기
- 오늘 할 일
  - 프로젝트에 필요한 라이브러리 알아보고 시작하기

## ✨ Day 24 : 2021년 8월 25일

#### 📌 김연희

- 어제 한 일
  - 어제오늘 회사일로 바빴다...😢
- 오늘 할 일
  - DB모델링을 위해 프로젝트 구텐베르크로부터 받아오는 데이터 검토
  - 프로젝트 구텐베르크 페이지 크롤링 실습(하다가 이슈가 발생함..)

#### 📌 강민서

- 어제 한 일
  - 루키 병원 다녀오고 나서 아무것도 안함..하....
- 오늘 할 일
  - 메인 페이지 만들기 시작하기, 어떤 형태로든 시작해보기😭

## ✨ Day 25 : 2021년 8월 26일

#### 📌 김연희

- 어제 한 일
  - 프로젝트 구텐베르크 페이지 크롤링하다가 이슈 발생
    - 처음 주제를 정하고 Jsoup으로 크롤링을 해봤을 때는 책 본문을 크롤링했었고 이슈를 발견하지 못했음
    - 책 메타데이터가 담긴 페이지를 크롤링했을 때 아래와 같은 html 주석을 발견하게 됨
    ```
    <!--
    DON'T USE THIS PAGE FOR SCRAPING.
    Seriously. You'll only get your IP blocked.
    Read http://www.gutenberg.org/feeds/ to learn how to download Project
    Gutenberg metadata much faster than by scraping.
    -->
    ```

    - 프로젝트 구텐베르크에 접속해서 하나하나 클릭하며 정독해서 읽던 중 다음과 같은 안내를 발견함
      - [https://www.gutenberg.org/ebooks/offline_catalogs.html](https://www.gutenberg.org/ebooks/offline_catalogs.html)
      - 책 메타데이터가 담긴 페이지에 관련해서 크롤링을 막은 것으로 보이며 해당 메타데이터는 csv, xml/rdf 파일로 얻을 수 있음(xml/rdf 파일이 더 자세하게 나타남)
    - 위의 파일을 다운 받아서 책 메타데이터 정보를 읽고 포함된 txt 파일을 다운받아서 책 내용을 가져와서 DB에 저장하는 방식으로 가야할 것 같음
- 오늘 할 일
  - DB모델링 완료하기

#### 📌 강민서
- 오늘 할 일
  - 리액트 개발 환경 구축 및 부트스트랩 적용
  - Next.js에 대해서 알아보기

## ✨ Day 26 : 2021년 8월 27일

#### 📌 김연희

- 어제 한 일
  - 프로젝트 구텐베르크 데이터 분석하고 구조 파악
    - 서버의 txt 파일 다운로드
    - txt 파일 한줄씩 읽으면서 25줄씩 끊어서 저장하기
    - txt 파일 작성하기 실습
  - 위키 Tech Stack 부분에서 백엔드 DB 부분 작성
    - [RDBMS와 NoSQL 중에서 RDBMS를 사용할 것이고 RDBMS 중에서도 MySQL을 사용하기로 결정](https://github.com/devyeony/project-jikji/wiki/Tech-Stack#mysql)
  - DB 모델링 80% 완료
    - 완벽하게 다 짜고 들어가려고 하지 말고 전반적으로 설계하고 직접 부딪혀보면서 필요시 수정해가는 방향으로 가야겠다
    - 조회/찜/리뷰/책갈피 부분 어떻게 설계할지 생각해보고 완성하기  
- 오늘 할 일
  - DB 모델링 조회/찜/리뷰/책갈피 부분 마저 설계해서 완료하기
  - API 대략적으로 설계

#### 📌 강민서

- 어제 한 일
  - [내용]
- 오늘 할 일
  - [내용]

## ✨ Day 27 : 2021년 8월 28일

#### 📌 김연희

- 어제 한 일
  - [ERD 작성 완료](https://www.erdcloud.com/d/X2r5zNNFvyszZskAs)
    - 개발하면서 놓친 부분 발견하면 계속해서 수정해가기
    - NULL을 최대한 허용하지 않는 것이 좋다는 것을 알게 됨
      - 해당 필드가 NULL인지를 구분하려면 이를 위한 공간이 따로 필요한데 저장 공간을 효율적으로 사용하려면 최대한 NOT NULL로 해야 함
      - 참고 : [https://yongji.tistory.com/23](https://yongji.tistory.com/23)
  - API 틀만 잡음
    - /user, /book, /book/translation, /book/review, /book/like, /book/read, /book/mark 정도로 큰 틀만 잡음
    - 하나하나 다 설계하려니까 다소 복잡하고 그 상황에 부딪혀야 더 효율적으로 짤 수 있을 것 같아서 큰 틀만 잡아놓고 설계와 개발을 투트랙으로 병행하며 계속해서 수정해가는 방향으로 가야겠음. 계속 계획만 세우다 보면 시작이 한도 끝도 없이 늦어지니까 주의하기!
  - [위키에서 Backend Tech Stack 작성](https://github.com/devyeony/project-jikji/wiki/Tech-Stack#-backend-tech-stack)
    - 대략적으로 사용할 기술들을 결정하고 사용 이유를 정리함. 추후 필요시 수정.
- 오늘 할 일
  - AWS 공부하고 서버 구축

#### 📌 강민서

- 어제 한 일
  - [내용]
- 오늘 할 일
  - [내용]

## ✨ Day 28 : 2021년 8월 29일

#### 📌 김연희

- 어제 한 일
  - AWS 서버에 프로젝트 배포 전 로컬에서 잘 실행되는지 확인
    - Sprint Boot 서버 실행되는지 확인
      - http://localhost:7000/ 으로 실행 잘 됨(포트 변경 : 8080->7000)
    - React 클라이언트 실행되는지 확인
      - Vue 쓴다고 설치했던 이후로 컴퓨터 포맷해서 없던 Node.js를 오랜만에 설치했는데 기억이 가물가물해서 폭풍 구글링
      - node_modules는 gitignore되므로 git clone 후 리액트 프로젝트 경로로 cd해서 npm install로 깔아줘야 한다.
      - 그리고 나서 npm start 해보니까 http://localhost:3000/ 로 리액트 클라이언트 실행되는 거 확인
      - 내가 백엔드 담당이지만 원활한 협업을 위해 리액트도 어느 정도 알긴 알아야 할 것 같아서 나중에 [리액트 튜토리얼](https://reactjs-kr.firebaseapp.com/tutorial/tutorial.html) 보면서 실습해봐야겠다.
  - 「스프링부트와 AWS로 혼자 구현하는 웹 서비스」 6장 읽고 실습
    - AWS EC2 인스턴스 생성 : [블로그에 글 작성](https://hayden-archive.tistory.com/459)하고 [위키](https://github.com/devyeony/project-jikji/wiki/AWS-서버-구축)와 연결
- 오늘 할 일
  - 「스프링부트와 AWS로 혼자 구현하는 웹 서비스」 6~8장 읽고 실습
  - 오후 8시 Google Meet DB 모델링 리뷰 및 스프린트 회고 회의

#### 📌 강민서

- 어제 한 일
  - [내용]
- 오늘 할 일
  - 오후 8시 Google Meet DB 모델링 리뷰 및 스프린트 회고 회의