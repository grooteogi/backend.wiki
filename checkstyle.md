Checkstyle
===

Checkstyle은 Java 소스 코드가 지정된 코딩 규칙을 준수하는지 확인하기 위해 소프트웨어 개발에 사용되는 정적 코드 분석 도구

사용법
---

### 명령어로 실행

```bash
cd api # 스프링 프로젝트로 이동
./gradlew -q checkstyleMain # main
./gradlew -q checkstyleTest # test
```

### 인텔리제이로 실행

![인텔리제이로 실행](https://user-images.githubusercontent.com/44942700/161364852-4fa3148d-656f-459e-859e-6feae893d0d7.png)

1. 인텔리제이에 있는 gradle 메뉴 클릭
2. [Tasks] - [verification] - [check] 더블클릭
3. main 및 test 코드 모두 정적 분석이 실행된다

오류 해결
---

![오류 발생한 경우](https://user-images.githubusercontent.com/44942700/161366322-9325fe05-22ab-4746-bd8c-5595015137b2.png)

오류가 발생하면 위와 같이 리포트 파일이 생성되었다고 알려준다.

![스크린샷 2022-04-02 오후 1 32 02](https://user-images.githubusercontent.com/44942700/161366349-ad1076f7-9bc4-441b-9528-0364ca15c35d.png)

해당 파일 링크를 클릭해서 들어가면 위와 같이 어디에 문제가 발생했는지 확인해볼 수 있다.