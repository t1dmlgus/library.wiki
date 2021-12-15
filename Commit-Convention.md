커밋 컨벤션
----

기본적으로 [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide) 을 준수합니다.


### 커밋 메시지 구조
```
type: Subject

body

footer
```

#### Type

- `feat` : 새로운 기능
- `fix` : 버그 수정
- `docs` : 문서 변경 사항
- `style` : 서식 지정, 세미콜론 누락 등(코드 변경 없음)
- `refactor` : 프로덕션 코드 리펙토링
- `test` : 테스트코드, 리펙터링 테스트코드(프로덕션 코드는 변경 없음)
- `build` : 빌드 작업, 패키지 관리자 구성 등(프로덕션 코드는 변경 없음)


#### Subject

- 길이는 50자 이하로 작성한다.
- 첫 글자는 대문자로 작성한다.
- 끝에는 마침표를 붙이지 않는다.
- 명령형을 사용하여 커밋한다.


#### Body

- Subject과 body 사이에는 빈 줄이 있어야 한다.
- 길이는 72자 이내로 제한한다.
- 커밋 메세지의 **What** 과 **Why** 를 작성한다.(**How** 는 작성하지 않는다)
- body 작성은 선택사항이다.

#### Footer

- footer 작성은 선택사항이다.
- issue tracker ID를 명시한다.

#### 자주쓰는 동사

 - 추가(Add)
 - 수정(Update),
 - 삭제(Delete)