## 접속자 수

```java
private Map<String, Integer> connectUsers;

@PostConstruct
private void setUp() {
    this.connectUsers = new HashMap<>();
}

public void connectUser(String status, String roomId, ChatMessage chatMessage) {
    if (Objects.equals(status, "Connect")) {
        connectUsers.putIfAbsent(roomId, 0);
        int num = connectUsers.get(roomId);
        connectUsers.put(roomId, (num + 1));
        saveFile(chatMessage);
    } else if (Objects.equals(status, "Disconnect")) {
        int num = connectUsers.get(roomId);
        connectUsers.put(roomId, (num - 1));
    }
    log.info("현재 인원 : " + connectUsers.get(roomId));
}
```

많은 사람이 채팅을 시작하고 종료하면서 접속자 수가 제대로 count 되지 않는 문제가 생겼다.

<br>

#### 문제
여러 사용자가 동시에 접속 및 접속 해제하는 경우에 동시성 문제가 발생할 수 있다. 

이로 인해 Map(connectUsers)에 대한 동기화가 보장되지 않고, 여러 스레드에서 동시에 맵을 수정하면 예기치 않은 결과가 발생할 수 있다. 

예를 들어, 여러 스레드가 동시에 connectUser method를 호출하면 접속자 수가 정확히 유지되지 않고 오류가 발생할 수 있다.

아래와 같이 변경했다.

```java
private Map<String, Integer> connectUsers;

@PostConstruct
private void setUp() {
    this.connectUsers = new ConcurrentHashMap<>();
}

public void connectUser(String status, String roomId, ChatMessage chatMessage) {
    log.info("[ connectUser ] roomId : " + roomId);
    int num = 0;
    synchronized (lock) {
        if (Objects.equals(status, "Connect")) {
            connectUsers.putIfAbsent(roomId, 0); 
            num = connectUsers.get(roomId);
            connectUsers.put(roomId, (num + 1));
            saveFile(chatMessage);
        } else if (Objects.equals(status, "Disconnect")) {
            num = connectUsers.get(roomId);
            connectUsers.put(roomId, (num - 1));
        }
        log.info("현재 인원 : " + connectUsers.get(roomId));
    }
}
```
**1. 동기화된 맵 사용**

Java에서는 ConcurrentHashMap 클래스를 사용하여 동시성 문제를 해결할 수 있다. 

ConcurrentHashMap은 여러 스레드가 안전하게 동시에 맵을 수정할 수 있도록 지원한다.

<br>

**2. 동기화 블록 사용**

synchronized (lock) 블록을 사용하여 여러 스레드 간의 동시 접근을 막고, 안전하게 맵을 수정할 수 있게 한다.

<br>

참고)  `public synchronized void connectUser(String status, String roomId, ChatMessage chatMessage) {}`

method에 synchronized 키워드를 추가하여 해당 메서드를 동기화할 수 있다. 

이렇게 하면 method 내에서 사용되는 모든 리소스에 대해 동기화가 적용된다.  

하지만 method 전체를 lock(잠금)으로 사용하므로 다른 스레드가 해당 메서드에 접근할 때 대기해야 한다. 

따라서 성능에 영향을 줄 수 있다. 

<br>

→ 동기화 블록 사용  

connectUser 메서드 내에서 synchronized 키워드를 사용하는 대신, 동기화 블록으로 특정 부분만 동기화할 수 있다. 

이 방법은 메서드 전체를 잠그는 것이 아니라 필요한 부분만 동기화하여 성능 향상을 기대할 수 있다.

<br>



synchronized 키워드는 Java에서 동시에 여러 스레드에서 접근할 수 있는 코드 블록이나 메서드를 동기화하는 데 사용된다. 

여러 스레드가 동시에 공유된 변수를 수정하는 경우 동시성 문제가 발생할 수 있다. 

동시에 변수를 수정하려는 스레드들이 서로의 변경 사항을 덮어쓰는 등의 문제가 발생할 수 있다. 

이런 경우, synchronized를 사용하여 해당 변수에 대한 접근을 동기화함으로써 한 번에 하나의 스레드만 변수를 수정할 수 있게 한다.

따라서 synchronized를 사용하여 접속자 수 계산 코드 블록을 동기화함으로써, 해당 코드 블록에는 한 번에 하나의 스레드만 접근할 수 있도록 보장한다. 

이렇게 하면 동시성 문제를 예방하고 접속자 수를 정확하게 계산할 수 있다.

<br>

내가 작성한 코드에서 roomId는 서로 겹칠 수가 없다.(admin 제외)

그래서 roomId가 서로 다른 경우에는 접속자 수 계산에 대해서는 동기화가 필요하지 않을 수 있다. 

하지만 접속자 수 계산 과정에서 다른 공유 데이터나 리소스에 대한 접근이 있을 경우, 그 부분에서 동기화가 필요할 수 있다. 

따라서 전체적인 코드의 동작과 동시성 문제의 가능성을 고려하여 synchronized 키워드를 사용했다.

→ 동기화 블록을 설정함으로써 여러 스레드가 connectUser 메서드의 해당 부분에 동시에 접근하는 것을 방지하고, 

connectUsers 맵의 값을 안전하게 업데이트할 수 있다. 동기화를 통해 접속자 수 계산과 관련된 데이터 일관성과 정확성을 유지할 수 있다.

<br>

참고로 synchronized 키워드는 단일 스레드 환경에서는 오히려 성능 저하를 가져올 수 있으므로, 동기화가 필요한 부분에만 적절하게 사용하는 것이 좋다고 한다.
<br><br>

---

## 랜덤 채팅
[blog 정리](https://haedal-uni.github.io/posts/%EB%9E%9C%EB%8D%A4-%EC%B1%84%ED%8C%85-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0/)   
    
<br><br>

---

## OAuth2
블로그에 정리(아래 적힌 error를 제외한 나머지 error 정리 글) → [Oauth2 적용](https://haedal-uni.github.io/posts/OAuth2-%EC%A0%81%EC%9A%A9/#error)

<br>

### 문제 : 로그인이 되지 않음
#### 1. HTTP ERROR 402
![image](https://user-images.githubusercontent.com/74857364/223949588-b1a7b919-aed1-4ce2-8e66-da2cd893e46a.png)

#### 2. invalid_user_info_response
`[invalid_user_info_response] An error occurred while attempting to retrieve the UserInfo Resource: 404 Not Found: "{"msg":"Not Found","code":-404}"`

### 해결 : application-oauth.properties 수정
기존에 Kakao라는 entity를 User로 바꾸면서 전부 수정을 했는데 이 부분이 application-oauth.properties까지 바뀌게 되면서 kakao가 user로 변경되었고 

`spring.security.oauth2.client.provider.kakao` 가 아닌 `spring.security.oauth2.client.provider.user`로 설정되어있었다.

그래서 1번과 2번은 user로 된 일부 설정을 kakao로 다시 설정했더니 제대로 동작하였다.

2번은 `spring.security.oauth2.client.provider.kakao.user-info-uri = https://kapi.kakao.com/v2/user/me` 부분이 잘못 작성됨

<br><br>

### 문제 : authorization_request_not_found
로그인 인증이 성공적으로 끝난 후 CustomOAuthService가 실행이 되는데

db에 없는 값을 저장하는 과정에서 에러가 떴다.

### 해결 : Mapper 수정
저장할때 nickname을 "sub"으로 세팅해뒀는데 받은 값에서는 "sub"라는 값이 없어서 오류가 났다.


받아오는 값에 대해 다시 설정

```java
Map<String, Object> kakao_account = (Map<String, Object>) attributes.get("kakao_account");
Map<String, Object> properties = (Map<String, Object>) oAuth2User.getAttributes().get("properties");
return User.builder()
    .kakaoId((Long) attributes.get("id"))
    .email((String) kakao_account.get("email"))
    .password("")
    .nickname( (String) properties.get("nickname"))
    .build();
}
```
<br><br>

### Authorization Request failed: java.lang.IllegalArgumentException: Invalid Client Registration with Id: user
이 부분에 대해서 오류는 검색이 되었지만 해결방법이 나와있지 않아서 디버깅도 해보고 db도 다시 만들어서 해보다가 추측하게 되었다.

```
@GetMapping("/user/login")
public String login(){
    return "login";
}
```
이 부분은 내가 로그인 구현할 때 Controller에 `/user/login` 으로 적용했는데 로그인 하려고하는 url로 직접 들어가면서 생긴 오류같다.

다른 url로 입력해서 Security가 알아서 로그인하는 페이지로 접속하게 해줘야 해당 오류가 뜨지 않았다.

<br><br>

---

### roomId 가져오기
redis를 통해서 roomId를 가져오는데 가끔 제대로 실행이 안될 때가 있다.

이유는 잘 모르겠다.

그래서 일단은 roomId를 제대로 가져오지 못하는 상황자체가 발생하기 때문에 다른 방법을 적용하기로 했다.

```java

```
