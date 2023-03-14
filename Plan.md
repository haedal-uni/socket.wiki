### 현재 구현한 것
- 기존에 채팅방을 생성하고 다시 들어갈 때 본인과 관리자만 다시 들어갈 수 있게 작성
- mysql (roomId, nickname)
- 관리자만 채팅 리스트 띄워놓기
- 채팅이 완료되면 채팅방 삭제시키기(+ 채팅 기록 삭제)
- CustomException 처리
- 채팅 내용 저장
- 랜덤 채팅 구현하기
- social login
- stomp + jwt

<br><br><br>

### 구현해야할 것
- 채팅방 5분 삭제 취소하기 → cancle을 활용해서 Timer를 중지시키면 실행될 예정인 모든 작업을 취소한다고 함
- 권한에 따라서 user와 관리자로 구분하기(현재는 nickname으로 구분)
- 관리자 채팅 페이지 따로 분리시키기
- stateless redis
- nickname 변경하면 token 재설정
