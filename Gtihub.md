## 브랜치 전략
- master, develop, feature 브랜치를 사용한다.
- master에는 매주 목요일 저녁에 머지하도록 한다.
- **feature** 브랜치는 각 기능을 개발하는 브랜치이다.
  - 주의점은 Fast-Forward로 머지하지 않고, Merge Commit을 생성하며 머지한다.
  - 네이밍은 feature/branch-name 과 같은 형태로 한다.
- **develop** 브랜치는 각자 작업한 기능들을 Merge하는 브랜치이다. (다음 버전을 위한 브랜치)
- **master** 브랜치는 현재 버전의 브랜치이다.

## 커밋 메시지
- 커밋 메시지 작성 시 본문에 작업 내용을 꼭 적는다.
### 커밋 메시지 Convention
- [Feat] : 기능추가 / 새로운 로직
- [Fix] : 버그수정
- [Chore] : 간단한 수정
- [Docs] : 문서 및 리드미 작성
- [Merge] : 머지, 충돌
- [Refactor] : 리팩토링