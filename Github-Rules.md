## **✨ Issue Management**

- 이슈 템플릿, 라벨링

## **✨ Branch Strategy**

- Git Flow 관련 참고 자료
    - [우아한 형제들 기술 블로그 - 우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)
- Branch 전략
    - 관리해야 할 브랜치가 많으면 통합이 어렵고 배포를 드물게 하게 되는 단점이 있음
    - 따라서 기본적으로 Git Flow를 따르되  CI/CD를 고려하여 release, hotfix 브랜치는 사용하지 않고 아래 3개의 브랜치를 사용함.
    - **main branch**
        - 현재 서비스 중인 제품의 상태와 일치하는 브랜치
        - 브랜치 이름으로 주종 관계를 암시하는 master 대신 main 사용함
    - **develop branch**
        - 현재 개발이 완료된 상태와 일치하는 브랜치
        - 다음 릴리즈를 위해 언제든지 배포될 수 있는 상태
        - develop branch에서 commit하고 main으로 push 하면 CI/CD가 이루어짐
    - **feature branch**
        - 기능을 추가하거나 이슈를 해결하기 위한 브랜치
        - 새롭게 브랜치를 생성할 때 다음과 같은 이름으로 생성
            - ex) feature/ISSUE-97
        - Pull Request 후 코드 리뷰를 받으면 최신 develop 브랜치에 merge 
        - 관련된 모든 작업이 완료되면 해당 feature 브랜치를 삭제

## **✨ Commit Rules**

- 

## **✨ Pull Request**

- 풀리퀘스트 템플릿