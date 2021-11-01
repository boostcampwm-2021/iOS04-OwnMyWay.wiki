### 🌱 브랜칭 전략
- [GitFlow](https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)

![Feature Branches](https://wac-cdn.atlassian.com/dam/jcr:b5259cce-6245-49f2-b89b-9871f9ee3fa4/03%20(2).svg?cdnVersion=485)

```
- Main: 최종 배포 브랜치
- Develop: 개발 결과 모으는 브랜치
- Feature: 각 기능 개발 브랜치 (ex. feat/login , fix/login)
```

### 🤝 커밋 컨벤션
```
유다시티 + α + 한글
- feat: 새로운 기능
- refactor: 구조 재조정
- fix: 버그 수정
- chore: 빌드, 릴리즈, 설정 등의 변경
- style: 코드 컨벤션에 관련된 변경 (SwiftLint와 관련된 변경)
- docs: 문서 변경
- design: UI 변경
```

### 📝 이슈 & PR 관리
```
- 월요일에 한주의 MileStone을 정하고 작성
- Task단위로 Issue를 미리 작성하고 Assignee & Milestone 설정
- Issue의 기능을 개발 완료하면 commit message에 작성하여 close (ex. git commit —allow-empty -m “close #3”)
- PR을 보낼때 commit에 등록된 Issue들은 자동으로 close
```