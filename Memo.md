### 비동기 정말 작동할까?
비동기 설정후에 `@Async`만 붙이면 동작한다고는 하는데 실제로 동작하는지 눈으로 확인해봤다.

Controller
```java
for (int i=0; i <20; i++){
    everyChatService.call(i);
}
```

Service
```java
@Async("executor") // 비동기
public void call(int i) {
   log.info("[Async] - " + i);
}
```
<img src = https://user-images.githubusercontent.com/74857364/219897561-fe3fa1c9-a680-4b40-b2da-4401a22fce60.png width="30%">

제대로 동작한다.

그렇다면 `@Async`를 빼면 순서대로 뜰까?

<img src = https://user-images.githubusercontent.com/74857364/219897925-5fadfca8-2796-492b-af1d-e89695a82ec1.png width="30%">
