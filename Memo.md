### 비동기 정말 작동할까?
비동기 설정후에 `@Async`만 붙이면 동작한다고는 하는데 실제로 동작하는지 눈으로 확인해봤다.

*Controller*
```java
for (int i=0; i <20; i++){
    everyChatService.call(i);
}
```

*Service*
```java
@Async("executor") // 비동기
public void call(int i) {
   log.info("[Async] - " + i);
}
```
<img src = https://user-images.githubusercontent.com/74857364/219897561-fe3fa1c9-a680-4b40-b2da-4401a22fce60.png width="30%">

제대로 동작한다.

그렇다면 `@Async`를 빼면 순서대로 뜰까?

<img src = https://user-images.githubusercontent.com/74857364/219897925-5fadfca8-2796-492b-af1d-e89695a82ec1.png width="20%">

<br><br>

---

### ClientAbortException 아예 안뜨게 하는 방법은 없는걸까??
[[기능 추가] 채팅방 알림 #16](https://github.com/haedal-uni/socket/issues/16) 에서 EventSource가 3초마다 재연결을 한다고 하는데

그러면 ClientAbortException이 떠도 다시 재연결을 할테니 이 오류는 가볍게 봐도 되는걸까??

<br><br>

---
