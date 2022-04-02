Checkstyle
===

Checkstyle은 Java 소스 코드가 지정된 코딩 규칙을 준수하는지 확인하기 위해 소프트웨어 개발에 사용되는 정적 코드 분석 도구

설정
---

### 인텔리제이에서 플러그인 설치

`환경설정` - `플러그인` - `checkstyle` 검색 후 설치

### 체크스타일 환경설정

- `환경설정` - `도구` - `Checkstyle` 클릭
- Configuration FIle에서 `+` 버튼 클릭

![스크린샷 2022-04-02 오후 11 16 26](https://user-images.githubusercontent.com/44942700/161387289-10563a25-cbc8-43c0-9c3a-b17038bb063b.png)
- Description에 `Custom`으로 입력

![스크린샷 2022-04-02 오후 11 15 40](https://user-images.githubusercontent.com/44942700/161387254-5685c89d-2787-4e1d-b2cd-e111877dc0f5.png)
- Use a local Checkstyle file에서 `/api/config/checkstyle/checkstyle.yml` 선택
- 추가된 custom 파일로 설정하고 적용

![스크린샷 2022-04-02 오후 11 16 50](https://user-images.githubusercontent.com/44942700/161387305-590d6753-17ba-4943-9e1e-a0a0e6719c3a.png)

### 코드 스타일 설정

- `환경설정` - `에디터` - `코드스타일` - `Java`

![스크린샷 2022-04-02 오후 11 23 03](https://user-images.githubusercontent.com/44942700/161387585-eedb204b-1eec-4585-86f0-e1398a4ec30a.png)

- `톱니바퀴 아이콘` - `구성표 가져오기` - `인텔리제이 코드 스타일`
- `/api/config/intellij-java-google-style` 열어서 설정

> 코드를 체크스타일에서 설정한 스타일(구글)로 짤 수 있도록 도와주는 설정

실행 방법
---

- 체크스타일 플러그인을 설치하면 인텔리제이 하단에 버튼이 생성되어 있다. 이것을 클릭하면 아래와 같은 창이 뜬다.

![스크린샷 2022-04-02 오후 11 29 47](https://user-images.githubusercontent.com/44942700/161387903-44cc74fe-9b47-441d-8779-1d7b9be0f8bf.png)

- 이 창에서 Rules를 아까 설정한 custom으로 지정되어 있는 지 우선 확인한다.
- 확인 했다면 검사를 실행하면 된다.
  - ![스크린샷 2022-04-02 오후 11 33 19](https://user-images.githubusercontent.com/44942700/161388021-1b043d11-2bcd-4842-b04e-0eeb5bba6be4.png) : 현재 파일만 검사
  - ![스크린샷 2022-04-02 오후 11 32 42](https://user-images.githubusercontent.com/44942700/161388004-81250f46-88dc-411b-bd4f-3c7a0c6e4a4e.png): 모듈 내에서 검사
  - ![스크린샷 2022-04-02 오후 11 33 58](https://user-images.githubusercontent.com/44942700/161388046-c0725485-b50a-453a-ab72-f9aa86ca934d.png): 프로젝트 내에서 검사
- 검사를 진행하고 에러를 확인해서 고쳐주면 된다.

추가 꿀팁
---

### 단축키
- 자동 줄 정렬
  - Windows: Ctrl+Alt+L
  - macOS: Opt+Cmd+L
- import 최적화
  - Windows: Ctrl+Alt+O
  - macOS: Ctrl+Opt+O

### 자동 import 최적화

`환경설정` - `에디터` - `일반` - `자동 가져오기`

![스크린샷 2022-04-02 오후 11 19 42](https://user-images.githubusercontent.com/44942700/161387428-dd3abc33-0fb0-4cdd-b401-86a47f2165f9.png)

