- 카카오 로그인(OAuth2)
- 고객센터
  - roomId로 분리(random)
  - SSE 적용(채팅 알림)
  - Redis로 nickname, roomId 저장
- 랜덤 채팅
  - roomId로 분리(random)
  - 2명과 채팅 (JMeter 참고 [Wiki - JMeter](https://github.com/haedal-uni/socket/wiki/JMeter#jmeter) )
  - 채팅 대기 20초(2명이 채워져야 채팅 가능)
  - Redis로 nickname, roomId 저장

<br>

## [#3] 채팅방 입장/퇴장 알림 및 채팅방 삭제 

<br>

왼쪽 : 관리자 페이지 , 오른쪽 : user 페이지 
![AC_ 20230128-054153](https://user-images.githubusercontent.com/74857364/215193463-51d7f814-8496-461d-86b4-9f04d94bb731.gif)

<br>

- 관리자만 전체 채팅방 리스트를 볼 수 있고 일반 유저는 본인 채팅방만 볼 수 있다.
- 관리자를 제외한 일반 유저만 입장/퇴장 알림을 띄워준다.
- 관리자만 삭제 버튼이 있고 삭제버튼을 누르면 채팅방은 삭제된다.
- 삭제된 채팅방에 접속하면 다시 채팅방 리스트 페이지로 되돌아간다.

<br><br>

---

## [#5] refactoring

왼쪽 : user 페이지 , 오른쪽 : 관리자 페이지

![AC_ 20230129-040520](https://user-images.githubusercontent.com/74857364/215354886-a39dda20-1b52-4e70-a958-ceb1e1fb1843.gif)

- 삭제 버튼을 누르면 5분뒤에 삭제하기
- 채팅방을 만들지 않은 경우 조회 시 CustomException 활용

<br><br>

---

## [#11] 채팅 저장하기 

왼쪽 : user 페이지 , 오른쪽 : 관리자 페이지

![AC_ 20230207-053150](https://user-images.githubusercontent.com/74857364/217248124-9e0ef4ff-30a0-4fd2-a3ff-8eef31909b54.gif)

- 채팅방을 나가도 이 전 기록을 볼 수 있다.

<br><br>

---

## [#16] 채팅방 알림 

![AC_ 20230216-035344](https://user-images.githubusercontent.com/74857364/226099124-2ffdd185-673a-468d-97ef-69fe3a526668.gif)

- 채팅방을 나갔을 때 새로 채팅이 오면 알림을 받아서 바로 채팅방에 접속할 수 있다.

---

## 관리자 & USER 채팅
왼쪽 : 관리자 페이지 , 오른쪽 : user 페이지 

![AC_ 20230405-010147](https://user-images.githubusercontent.com/74857364/229852178-a4c36349-6df4-4af3-b128-e4e5d0cd8a78.gif)

- 채팅방에 접속하지 않을 경우 안읽은 메세지 수를 목록에 띄워준다.     
접속을 해제 하더라도 채팅 기록에 안읽은 메세지 수를 count해서 저장한다. (admin, user 구분해서 저장)
