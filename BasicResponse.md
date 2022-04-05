BasicResponse
===

기본적인 Api Response를 처리하기 위한 Custom 객체로 아래와 같은 필드를 리턴한다.

- `status`: Http 상태코드
- `message`: 메시지
- `count`: 리스트인 경우 갯수
- `data`: 데이터(Object)

사용 예시
---

```java
public ResponseEntity<BasicResponse> getAllUser() {
    List<User> userList = userService.getAllUser();

    return ResponseEntity.ok(BasicResponse.builder()
        .count(userList.size())
        .data(userList)
        .build());
  }
```

주의사항
---

- status는 별도로 지정하지 않는다.
  - 기본적으로 `HttpStatus.OK.value()`인 `200`을 반환
- 나머지 필드는 `builder`나 `setter`를 이용하여 대입
  - 대입하지 않은 필드는 null값이 된다.
  - null값은 api 리턴되지 않도록 설정해두었다.
    - 해당 설정이 궁금하다면 [여기](https://github.com/grooteogi/backend/blob/develop/api/src/main/resources/application.yml)를 참조
