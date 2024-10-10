## 📌 Git Convention

### 🌳 브랜치 전략

브랜치 전략은 기본적으로 `git-flow` 전략을 사용하며, `merge commit` 으로 브랜치를 병합합니다.

> #### 브랜치 종류 (PREFIX)
> 1. `feature` : 새로운 기능을 추가하는 경우
> 2. `fix` : 버그를 수정하는 경우
> 3. `refactor` : 코드를 리팩토링하는 경우
> 4. `style` : CSS 스타일시트 수정과 관련된 작업을 진행하는 경우
> 5. `docs` : 문서를 추가하거나 수정, 삭제하는 등의 작업을 진행하는 경우
> 6. `chore` : 빌드 스크립트 수정, 패키지 설치 등 기타 변경사항이 발생한 경우
> 7. `test` : 테스트 코드 관련 작업을 진행하는 경우
> 8. `release` : netlify 에 배포를 진행하는 경우
> 9. `main` : GET-P Production server 에 배포를 진행하는 경우

1. `remotes/develop` 브랜치를 local 로 pull 합니다
2. `<PREFIX>/GETP-000` 와 같이 prefix 와 생성된 JIRA 티켓 넘버로 브랜치를 생성합니다
3. 생성된 브랜치에서 작업 후 `origin/develop` <- `<PREFIX>/GETP-000` 로 PR 을 생성합니다.


### 💾 커밋 컨벤션

커밋 컨벤션은 브랜치 전략에서 사용되는 **PREFIX** 를 사용하여 커밋 메시지를 작성합니다

> 예) `feature : ProjectCard 컴포넌트 구현`