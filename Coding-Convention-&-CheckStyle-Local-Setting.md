## CodeStyle Setting 맞추기
* IntelliJ에서 File → Manage IDE Settings → Import Settings → settings.zip 클릭 → Import할 설정 항목에서 Code Style, Code Style(Schema) 선택  
* Setting -> Code Style -> Java 에서 Schema: Naver-coding-convention-v1.2로 변경
## CodeStyle 자동으로 적용하는 방법
Ctrl + Alt + L 누르면 자동으로 Code Style(코딩 컨벤션) 적용  
* 저장(ctrl+s) 시마다 코딩 컨벤션을 적용하고 싶다면   
File → Settings → Tools → Actions on Save 또는 Settings 검색창에 Save라고 검색해서 나온 항목을 선택한다.  
Reformat code(저장 시 자동으로 포맷 적용)을 체크한다. (추가로 불필요한 코드 제거를 위해 Optimize imports(저장 시 사용하지 않는 import 제거)도 체크하기)
## CheckStyle 사용법
CodeStyle뿐만 아니라 Naming같은 코딩 컨벤션 규칙을 준수했는 지 검사하는 도구
* 빌드를 하거나 cmd에 gradle check 입력 시 코딩 컨벤션을 준수하지 않았다면 에러 메시지 출력
* cmd에 gradle check 입력시에도 컨벤션을 준수했는 지 체크하고 준수하지 않았다면 에러 메시지 출력
## CheckStyle 검사에 적용할 파일 추가하거나 제외하기
현재 CheckStyle은 src/main/java에만 적용되도록 설정되어 있다. 
* 파일 제외: checkstyle 폴더의 naver-checkstyle-suppression.xml에 추가
* 파일 추가: build.gradle에서 checkstyleMain.source = fileTree에 추가하면 된다.
## CheckStyle 내장 플러그인이 아닌 IDE에서 직접 플러그인 설치하는 법
설치하는 법: https://bestinu.tistory.com/m/64

**설치 후 CheckStyle 적용**
* CheckStyle -> Check Project -> 경고 나는 파일 가서 Ctrl+Art+L or Ctrl+S 누르면(코드 스타일 적용) 보통 경고창 많이 사라진다.(어느 정도 정리해주기 때문에)
* 코드 스타일 적용하기 전 이미 저장된 코드 포맷해주고 싶을 때 Ctrl+S 누르면 변화가 없기 때문에 Ctrl+Art+Enter 클릭