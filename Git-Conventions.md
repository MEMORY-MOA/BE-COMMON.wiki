## Commit Message Convention

### 메시지 구조


> Type(Option) : 제목

> 예) Feat : In progress of adding login function

### Type 구분
<html>
<body>
<!--StartFragment-->

타입 이름 | 설명
-- | --
Feat | 새로운 기능을 추가할 경우
Fix | 버그를 고친 경우
Design | CSS 등 사용자 UI 디자인 변경
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
Refactor | 프로덕션 코드 리팩토링
Comment | 필요한 주석 추가 및 변경
Docs | 문서를 수정한 경우
Test | 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
Chore | 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우

<!--EndFragment-->
</body>
</html>

## Git Branch Convention
<html>
<body>
<!--StartFragment-->

Branch Type | 설명
-- | --
Master | 최종적으로 배포되는 브랜치
Develop | Master 브랜치에서 배포하기 전 Develop 브랜치에서 Merge를 진행하고 버젼을 관리
Feature | 기능별 개발 브랜치. 예) Feature/Login 과 같이 브랜치 이름을 설정
Hotfix | 급하게 고쳐야 할 문제가 있을 경우 사용하는 브랜치. Master 브랜치에 문제가 있을 경우 Hotfix 브랜치를 따서 오류만 수정하고 Master과 Develop 브랜치에 merge한다.

<!--EndFragment-->
</body>
</html>

commit message는 다음과 같이 작성한다.
type: subject
(enter)
body
(enter)
footer

commit type
feat : 새로운 기능 추가
fix : 버그 수정
design : CSS 등 사용자 UI 디자인 변경
docs : 문서 수정
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor : 코드 리펙토링
test : 테스트 코드, 리펙토링 테스트 코드 추가
chore : 빌드 업무 수정, 패키지 매니저 수정
comment : 주석 추가 및 변경
ex) feat: 타임캡슐 생성
feat 뒤에는 space 없고, : 뒤에만 space 있다.

Body
본문은 한 줄 당 72자 내로 작성
최대한 상세히 작성
무엇을 변경했는지 또는 왜 변경했는지 작성
ex) Socket을 1:1에서 N:N으로 수정
 1:1 캡슐이 아니라 여러 명과 실시간으로 소통하는 것이기 때문에 수정

Footer
꼬리말은 선택사항이기 때문에 작성하지 않아도 된다.
issue tracker를 작성할 때 사용
이슈 트래커 유형은 다음 중 하나를 사용한다.
Fixes: 이슈 수정중 (아직 해결되지 않은 경우)
Resolves: 이슈를 해결했을 때 사용
Ref: 참고할 이슈가 있을 때 사용
Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
ex) Fixes: #45 Releated to #34, #23

최종적인 예시는 다음과 같다.
feat: 회원 가입 기능 구현

SMS, 이메일 중복확인 API 개발

Resolves: #123
Ref: #456
Related to: #48, #45


이게 좀 복잡하다싶으면
[#48] feat: 회원 가입 기능 구현

SMS, 이메일 중복확인 API 개발

이게 나을까 싶기도 함