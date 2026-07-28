# Chat
참고) [Chat 총 정리](https://haedal-uni.github.io/posts/Chat-%EC%A0%95%EB%A6%AC/)

<br>

## WebSocket
기존엔 WebSocket으로만 채팅을 진행했으나 

사용자별로 채팅방을 구분하고 front에서 보내주는 MessageType에 따라 실행되는 로직을 구분할 수 있도록

Stomp 프로토콜을 적용하여 개선했다.  

참고) [WebSocket 정리 글](https://haedal-uni.github.io/posts/WebSocket/)      

<br><br>    

## File 
참고) [JMH 정리 글](https://haedal-uni.github.io/posts/JMH/)  

### 파일 저장 방식 변경
파일에 데이터를 저장할 때 가독성을 위해 설정 변수들을 각각 한 줄에 하나씩 넣었다.

```
{
    "roomId": 123,
    "type" : "TALK",
    "sender": "nickname",
    "message" : "hi",
    "adminChat": 1,
    "userChat": 0
}, {
    "roomId": 123,
    "type" : "TALK",
    "sender": "nickname",
    "message" : "hi",
    "adminChat": 2,
    "userChat": 0
}
```

그러다 보니 마지막 글을 가져올때 끝에서부터 7줄을 읽어야 했다.
 
<br>

수정 후에는 모든 값을 한 줄에 넣는 방식으로 변경하여 가독성과 편의성을 개선했다.  

<img src = https://github.com/dal-cho/adme/assets/74857364/63f5a448-e0e3-480d-b7c2-81c1835e19fe width="70%">   
 
<br><br>    

**JMH를 사용한 성능 테스트 결과**

파일 저장 방식을 바꾼 뒤 마지막 글 조회 속도를 JMH로 측정했다.

- `testOriginal` : 끝에서부터 개행을 세면서 역방향으로 읽는 기존 방식
- `testImproved` : 파일 포인터를 마지막 줄 앞으로 한 번만 옮겨서 한 줄만 읽는 방식

<br>

| Benchmark | Score |
|---|---:|
| `testOriginal` | 7.227 ± 4.740 ms/op |
| **`testImproved`** | **1.636 ± 0.081 ms/op** |

<br>

평균 실행 시간이 7.227 ms/op에서 1.636 ms/op로 약 **4.4배** 개선되었다.

에러 범위도 ± 4.740 ms/op에서 ± 0.081 ms/op로 줄었다.

기존 방식은 읽어야 하는 양이 그때그때 달라서 편차가 컸는데

개선한 방식은 한 줄만 읽기 때문에 실행할 때마다 1.6ms로 거의 일정하게 나온다.

배수보다 이 **편차가 사라졌다는 점**이 더 중요하다고 생각한다.

<br>   

### 마지막 글 조회 최적화  
채팅방을 키고 닫기를 자주하면서 계속 파일을 열고 마지막 글을 조회하는 횟수가 많아졌다.  

조회하는 횟수를 줄이기 위해 파일에 채팅 기록을 저장할 때 Map에 해당 글을 저장하고 

마지막 글을 조회할때 해당 Map에 값을 꺼내오는 방식으로 파일을 조회하는 횟수를 줄였다.
 
<br><br>    

## Broker 
초반에는 내장된 SimpleBroker를 사용했으나, 채팅 이용자 수의 증가는 메모리 부담이 커지게 된다. 

Redis로 broker를 변경하여 데이터를 빠르게 읽고 쓸 수 있게 하고, 또한 서버의 부담을 줄일 수 있었다.

참고) [Redis pub/sub](https://haedal-uni.github.io/posts/Redis-pub&sub/)  

<br><br>

---
