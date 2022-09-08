> # Issues, Pull requests, Projects, Wiki 활용
## branch 전략: Git-flow
- feature > develop > main
- Main branch
    - 배포 가능한 상태만을 관리하는 브랜치
- Develop branch
    - 통합 브랜치의 역할, default 브랜치로 설정함.
- Feature branch
    - 기능을 개발하는 브랜치, develop 브랜치로부터 분기
    - 브랜치 명은 'feature/#이슈번호' 형태로 통일
    - 기능을 다 완성할 때까지 유지하고, 다 완성되면 develop 브랜치로 merge
- 피드백이나 도움이 필요할 때, 그리고 merge 준비가 완료되었을 때는 develop 브랜치로 Pull Request를 생성한다.
- 기능에 대한 리뷰와 논의가 끝나면 develop 브랜치로 merge한다.

## 규칙
- 커밋 메시지는 '[#이슈번호] Feat: @@@@ 기능 구현' 형태로 통일한다.
- 이슈를 생성할 때는 자신이 해야 할 일이 무엇인지 누구나 쉽게 파악할 수 있도록 자세히 작성한다.
- PR을 올릴 때는 자신이 한 일이 무엇인지 누구나 쉽게 파악할 수 있도록 자세히 작성한다.
- **항상 프로젝트는 최신 상태를 유지한다.(develop 브랜치에서 Pull!)**