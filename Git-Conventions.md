> Feature/Signup<br><br>[#48] feat: 회원 가입 기능 구현<br>SMS, 이메일 중복확인 API 개발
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

## commit message 작성 방법
<html>
<body>
<!--StartFragment-->
type: subject

(enter)

body

(enter)

footer


Body (필수X - 변경사항 있을 시 필수!!!!)
본문은 한 줄 당 72자 내로 작성

최대한 상세히 작성

무엇을 변경했는지 또는 왜 변경했는지 작성

ex) Socket을 1:1에서 N:N으로 수정

 1:1 캡슐이 아니라 여러 명과 실시간으로 소통하는 것이기 때문에 수정
<br/>
<br/>

<!--EndFragment-->
</body>
</html>
