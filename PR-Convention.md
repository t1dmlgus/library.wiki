
## Issues 

### ISSUE_TEMPLATE 구조

```
Part: Title

Subject

Detail

```
 - Part : 개발 파트( BE, FE 등 )
 - Title : 길이는 50자 이하로 첫 글자는 대문자로 작성하며 끝에는 마침표(.)를 붙이지 않고 명령형으로 작성한다.
 - Subject : 이슈 주제를 작성한다.
 - Detail : 구현할 내용을 명세한다.

### 이슈 작성 시 주의사항

 - ISSUE_TEMPLATE 을 기반으로 작성한다.
 - Assignee : 해당 이슈를 진행 할 사람을 지정한다.
 - Labels : 개발 파트( BE, FE 등 ), 기능 ( Feat, Refactor 등 ) 을 지정한다.
 - Project : 관련 프로젝트 지정한다.
 - MileStone : 관련 MileStone 지정한다.

<br>
<br>


## Pull request

### PR_TEMPLATE 구조

```
Type : Title[ISSUE-Number]


이슈 번호

개요

작업 내용

테스트

주의사항

```


- Type : 기능(feat, refector 등)
- Title : 길이는 50자 이하로 첫 글자는 대문자로 작성하며 끝에는 마침표(.)를 붙이지 않고 명령형으로 작성한다.
- ISSUE-Number : 해당 이슈 번호를 작성한다.
- 이슈 번호 : 이슈번호를 작성한다.
- 개요 : PR 목적을 작성한다.
- 작업내용 : 작업한 내용을 서술하고 커밋 id를 붙인다.
- 테스트 : 테스트 케이스를 작성하고 커밋 id를 붙인다.
- 주의사항 : 주의깊게 봐야하거나, 피드백 받기를 원하는 시점을 명시한다.


### PR 작성 시 주의사항

- PR_TEMPLATE 을 기반으로 작성한다.
- PR의 의도에 맞는 커밋만 추가하며, PR의 의도와 다른 작업은 추가적으로 issue와 PR을 생성한다.
- Labels을 사용하여 Pull Request의 상태를 표시한다.
  - `Marge Needed` : 리뷰어가 리뷰를 완료하고 Approve 해주어 Merge 해도 문제가 없는 상황
  - `Review Needed` : PR을 올렸을 때, 피드백을 수정했을 때 리뷰어가 리뷰해주어야 하는 상황
  - `Work In Progress`,`WIP` : 작업중인 상황
- 기본적으로 1개의 PR은 1개의 이슈 단위로 작성한다.
- 코드리뷰 내용 반영할때마다 커밋 id를 남긴다.
  `Fixed in a4994ec.`
- PR시 기존 브랜치 삭제한다.
- 짧은 답변이라도 어조를 명확히 하며, 이모지를 사용할 수 있도록 한다.

### 참고
- [How to write the perfect pull request](https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request),
- [Introducing draft pull requests](https://github.blog/2019-02-14-introducing-draft-pull-requests/)
- [헤이딜러 개발팀 모두가 행복한 개발/PR관리 방법 7가지](https://medium.com/prnd/%ED%97%A4%EC%9D%B4%EB%94%9C%EB%9F%AC-%EA%B0%9C%EB%B0%9C%ED%8C%80-%EB%AA%A8%EB%91%90%EA%B0%80-%ED%96%89%EB%B3%B5%ED%95%9C-%EA%B0%9C%EB%B0%9C-pr%EA%B4%80%EB%A6%AC-%EB%B0%A9%EB%B2%95-7%EA%B0%80%EC%A7%80-1d4cd5d091f0)
- [PR 컨벤션 (PR Convention) · routinder/routinder_front Wiki · GitHub](https://github-wiki-see.page/m/routinder/routinder_front/wiki/PR-%EC%BB%A8%EB%B2%A4%EC%85%98-(PR-Convention))