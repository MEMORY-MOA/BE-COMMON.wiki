# 1. Convention Rule

## 1.1 File Name Convention Rule

### 패키지 명명 규칙

* 단어 갯수와 상관없이 소문자로 시작
* 모두 소문자로 사용하는 것을 권장 (가독성을 위해서는 위반해도 됨: Camel 규칙 등)
* 가급적 한 단어 사용을 권장 (상위 패키지 한단어, 하위 패키지 한단어씩)
* 여러 사람 또는 기업과 협업할 경우 표준 패턴을 따름 (개인용으로 쓸 때는 무의미)
* ex) com.moa.<업무명><업무영역>.controller (업무명: timecapsule, 업무영역: friends)

### 클래스 명명 규칙
* 대문자로 시작
* 명사로 시작
* 두 번째 단어부터는 소문자도 되지만 대문자로 시작하는 것을 권장
* ex) MyCustomClass

## 1.2 Coding Convention Rule

### 메소드 명명 규칙(메소드 뿐만 아니라 객체 변수, 변수, 필드 선언도 이와 같음)
* 동사로 시작
* 2개 이상 단어 조합 시 Camel 규칙 사용
* ex) getFirstName

### 객체 변수, 변수, 필드 선언 명명 규칙
* 2개 이상 단어 조합 시 Camel 규칙 사용
* ex) getFirstName

_객체 이름을 함수 이름에 중복해서 넣지 않는다._
_ex) line.getLength() (O) / line.getLineLength() (X)_

### 상수 명명 규칙
* 대문자와 '_'(언더스코어)로 구성
* 명사로 작성
* ex) PAGE_SIZE

### 컬렉션 명명 규칙
컬렉션은 복수형을 사용하거나 컬렉션을 명시해준다.
 ex) List ids, Map<User, Int> userToIdMap ...

### 업무 Mapper Interface 메소드명 규칙

데이터 구조 종속적인 단위로 개발

<html>
<body>
<!--StartFragment-->

동사 | 설명 | 예
-- | -- | --
insertXXX | 한 건의 데이터를 생성하는 경우 | void insertCode(Code)
updateXXX | 한 건의 데이터를 변경하는 경우 | void updateCode(Code)
deleteXXX | 한 건의 데이터를 삭제하는 경우 | void deleteCode(Code)
selectXXX | 한 건의 데이터를 조회하는 경우 | CodeDTO selectCode(CodeDto)
selectXXXList | 여러 건의 데이터를 조회하는 경우(List<DTO>리턴) | List selectCodeList(CodeDto)
updateXXXList | 여러 건의 데이터를 변경하는 경우 | void updateCodeList(Code...)
deleteXXXList | 여러 건의 데이터를 삭제하는 경우 | int deleteCodeList(Code...)
insertXXXList | 여러 건의 데이터를 생성하는 경우 | void insertCodeList(Code...)
saveXXXList | 여러 건의 데이터를 생성, 변경, 삭제 하는 경우 | void saveCodeList(Code...)

<!--EndFragment-->
</body>
</html>

## 1.3 Structure
* Controller에서는 최대한 어떤 Service를 호출할지 결정하는 역할과 Exception처리만을 담당 (Controller 단에서 로직을 구현하는 것을 지양)
* 도메인 서비스 만들어지는 것 지양 ex) User라는 도메인이 있을 때, UserService로 만드는 것 지양 => 기능 별로 세분화 (UserRegisterService, UserEmailService 등...)

## 1.4 Programming
**파라미터 변수와 내부 변수를 구별할 땐 언더바가 아닌 this로 구별**

ex) this.name = name (O) / name = _name (X)

**annotation 기반 개발**

@SpringBootApplication, @Controller (역할 별 객체 생성 - @RequestMapping, @ResponseBody, @RequestBody, @Service, @Repository, @Autowired, @Mapper

## 1.5 File Encoding

**UTF-8 사용**

* 텍스트 파일을 다른 환경에서 열 때 인코딩 방식이 일치하지 않으면 파일 내의 문자가 제대로 표시되지 않는 문제 발생
* 협업할 때, 동일한 인코딩 방식을 사용하여 파일을 편집하고, 저장하여 일관성 유지
* UTF-8은 현재 가장 많이 사용되는 유니코드 문자 집합 중 하나로, 전 세계 대부분의 문자를 지원하기 때문에 좋은 선택인 것 같음

## 1.6 기타
이외에도 import, 변수 선언, 들여쓰기, 중괄호, 줄바꿈, 공백 관련 규칙은 아래 링크 참고 (아래 2번에 나오는 IntelliJ Java 코딩 컨벤션을 적용하는 것이 좋아보임)

**네이버 캠퍼스 핵데이 Java 코딩 컨벤션:** https://naver.github.io/hackday-conventions-java/#constant_uppercase

**Google Java Style Guide:** https://google.github.io/styleguide/javaguide.html

# 2. IntelliJ Java 코딩 컨벤션 적용
네이버, 구글 등에서 지정한 Java Conding Convention을 IntelliJ Formatter + Checkstyle을 이용하여 InteliJ에 쉽게 적용할 수 있다. 또한 커스터마이징도 가능해서 원하는 컨벤션을 추가 및 수정해서 적용하면 좋을 것 같다.

* **IntelliJ Fromatter:** IntelliJ에서 Formatter는 코드 스타일 규칙에 따라 코드를 자동으로 포맷팅하는 기능, 사용자가 정의한 포맷터를 만들거나 다른 사람이 만든 포맷터를 가져와 사용 가능

* **Checkstyle:** Java 소스 코드가 지정된 코딩 컨벤션을 준수하는지 확인하기 위한 정적 코드 분석 도구

**네이버 캠퍼스 핵데이 Java 코딩 컨벤션 문서:** https://naver.github.io/hackday-conventions-java/

**네이버 캠퍼스 핵데이 Java 코딩 컨벤션 Github:** https://github.com/naver/hackday-conventions-java

## 2.1. 적용 방법
**Formatter & Checkstyle 설정 방법:** https://naver.github.io/hackday-conventions-java/#intellij-formatter
* Formatter 설정을 통해 저장 시 마다 코딩 컨벤션 자동 적용할 수 있다.
* Checkstyle을 통해 지정된 규칙에 어긋나는 경우 컴파일 시 경고나 에러를 띄워줌으로써 컨벤션을 엄격히 준수할 수 있다. 

## 2.2. 커스터마이징
**Checkstyle 커스터마이징:** https://naver.github.io/hackday-conventions-java/#checkstyle-customizing

**Checkstyle 검사 대상에서 제외**: https://naver.github.io/hackday-conventions-java/#checkstyle-rule-suppressions

**IntelliJ 커스터마이징:** https://naver.github.io/hackday-conventions-java/#intellij-customizing

**IntelliJ Formatter 검사 대상에서 제외:** https://www.jetbrains.com/help/idea/reformat-and-rearrange-code.html

## 2.3. 검사할 수 없는 규칙

검사할 수 없는 규칙은 따로 명세서를 작성하여 지킨다. 또한 Formatter에 없는 코드 스타일은 직접 만든다.

**Checkstyle로 검사할 수 없는 규칙:** https://naver.github.io/hackday-conventions-java/#checkstyle-rule-limitation

**Formatter에 직접 적용할 코드 스타일 설정하는 법:** https://www.jetbrains.com/help/idea/2021.1/configuring-code-style.html#editorconfig