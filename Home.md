### Github Wiki 정리 방법
- https://hbase.tistory.com/223

- https://jinger.tistory.com/entry/%EA%B9%83%ED%97%88%EB%B8%8C-Wiki

- 본인이 문서화 할 문서를 New Page를 통해서 작성한다.

- 그 다음, 커스텀 바 편집을 통해서 인덱싱을 URL 참조를 통해 직접 정리한다.(Link를 통해 직접 만든 Wiki 페이지 URL을 걸어줘야함)

### Github & Jira 연동
- Github Clone으로 로컬에 연동

- [Jira 개념](https://medium.com/dtevangelist/devops-jira%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85-1%EB%B6%80-63c71489f21d)

- Epic - Story/Task - SubTask 단위로 나눔

- Jira Issue를 feature 브랜치 대행으로 Jira Issue로 만들어서 작업, 트랙킹 가능 + Commit 메시지 & PR내의 연동 가능

- 평소 Github 작업대로 진행하면서 Commit 메시지 & PR에서 Jira Issue 기반으로 작업을 진행하면 사전에 정한 Issue대로 트랙킹해서 코드를 볼 수 있게 작업 가능

##### 작업 순서
Jira -> 작업 -> commit(Jira에 적은거 기반으로 메시지 수정) -> PR(설명할 필요 있는거 메시지에 적기)

### Coding Convention & Linting
- Linting 적용 시 아래 글과 글 안 레퍼런스 참고, 직접 뭐가 있는지 체크해서 커스텀하게 하거나 제너럴 한 부분만 체크하게 할 수 있음 or 자동화 툴을 달아서 Code Smell을 Sonar Qube 등을 활용하여 정적 분석하는 방법도 있긴함

- [참고](https://velog.io/@dlwpdlf147/%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98-%EA%B0%95%EC%A0%9C%ED%95%98%EA%B8%B0-feat.-Ktlint-Detekt)

### Git & Commit Convention