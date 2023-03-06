## 고객센터 채팅
기능 | Method | URI | request | response
|:---:|:---:|:---:|:---:|:---:
전체 채팅방 조회 | GET | /rooms | - | List<ChatRoomDto> 
유저 채팅방 조회 | GET | /room/one/{nickname} | nickname | ChatRoomDto 
채팅방 생성 | POST | /room | - | ChatRoomDto
채팅방 삭제 | DELETE | /room/one/{roomId} | roomId | - 
채팅방 삭제 후 재 접속 막기 | GET | /room/{roomId} | roomId | boolean 
채팅방 기록 저장 | POST | /room/enter/{roomId}/{roomName} | roomId, roomName | - 
채팅방 기록 조회 | GET | /room/enter/{roomId}/{roomName} | roomId, roomName | Object 


## 랜덤 채팅

## 고객센터 알림
기능 | Method | URI | request | response
|:---:|:---:|:---:|:---:|:---:
채팅방 구독 | GET | /room/subscribe | nickname | List<ChatRoomDto> 
채팅방 알림 | GET | /room/publish | nickname, roomId | -
