## ✨ Visualization
[기술스택 시각화 이미지]

## ✨ Backend Tech Stack
#### OpenJdk 11
-
#### Spring Boot
- 
#### Gradle
- 
#### MySQL 
- 우리 프로젝트의 특징상 프로젝트 구텐베르크에 새로운 책이 업로드될 때마다 우리 쪽 DB에도 데이터가 저장이 되어야 한다. 프로젝트 구텐베르크로부터 가져올 데이터 구조가 명확하므로 데이터 무결성을 보장하고 데이터를 중복없이 한번만 저장할 수 있는 RDBMS를 선택했다.
- NoSQL은 대용량 데이터의 읽기에 유리하지만, 우리 프로젝트에서 특히 책 번역문 테이블은 수정이 자주 일어나고 회원 테이블, 책 정보 테이블, 책 원문 테이블, 책 번역문 테이블 등 관계를 맺고 있는 부분이 많아서 조인 연산이 가능한 RDBMS가 더 적합하다.
- 오픈소스 RDBMS 중에서도 PostgreSQL보다 MySQL이 UPDATE문 성능이 더 좋은 점을 고려하여 MySQL을 선택했다.
  - PostgreSQL은 UPDATE를 할 때 과거 행을 삭제하고 INSERT처럼 변경된 데이터를 가진 새로운 행을 추가하는 형태라서 UPDATE가 느리다.
#### Spring Rest Docs
- 

## ✨ Frontend Tech Stack
#### React.js
- SPA 프레임워크 / React / Vue / Angular