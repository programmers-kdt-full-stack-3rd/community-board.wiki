## 채팅방

### 0. 로그인 시 소켓 연결
1. client : 로그인 시 소켓 연결 (access token 보냄)
2. server : 로그인 인증 및 인가 미들웨어( 의논 필요: 필요한가 ? )
   - socket.handshake.headers.cookie ( 쿠키 데이터 )
   - io.use : 미들웨어 인증 및 인가 확인
3. server : socket.id 매핑 ( db or mem )
   - sessions : sessionId => socket.id
   - usrRooms : sessionId => roomId[]
4. server : 참가한 채팅방에 join ( 새로 들어갈 시 시스템 메시지 room 모두에게 broadcasting )
   - 소켓 root namespace에 접속 인원 확인: io.engine.clientsCount
   - 채팅방(room)별 접속 인원 확인: io.sockets.adapter.rooms.get(room).size
   ( io.sockets.adapter.rooms.get(room) : room에 연결된 클라이언트 소켓에 대한 Set )
5. server : 세션 id(users.id) 및 전달
6. 성공 (client) : 로그인한 페이지로 이동
7. 실패 (client) : socket.on 콜백 함수에서 에러 핸들링 ( 로그인 페이지로 이동 )

### 1. 채팅방 생성
1. client : 채팅방 생성 모달에서 채팅방 만드는데 필요한 정보와 함께 요청보냄
2. server : 받은 data로 채팅방 생성 (DB에 추가)
3. server : 성공 여부 전달 (socket status code)
4. 성공 (client) : 해당 채팅방으로 이동
5. 실패 (client) : 에러 핸들링 (실패했어요 메세지 보여주는 거)

### 2. 채팅방 검색
1. client : keyword 보냄
2. server : keyword가 포함된 채팅방 리스트를 DB에서 조회함
3. server : 채팅방 리스트 전송 (0개여도 전송), 성공 여부
4. 성공 (client) : 리스트 0 개 -> 없음 / 있으면 pagenation으로 리스트 보여주기
5. 실패 (client) : 연결 안됨 표시? 재접속 시키기?

@ pagenation : {index (default 0) , perPage (default 5)} -> 혹시 반응형 할거면 수정하는 기능 넣기 ㅋㅋ

### 3. 내 채팅방 조회 ( 0번과 duplicate )
1. client : user_id or token -> 인증 거침
2. server : user_id가 들어가 있는 채팅방 리스트를 DB에서 조회함
3. server : 채팅방 리스트 전송 (0개여도 전송), 성공 여부
4. 성공 (client) : 리스트 0 개 -> 없음 / 있으면 pagenation으로 리스트 보여주기
5. 실패 (client) : 연결 안됨 표시? 재접속 시키기?

### 4. 채팅방 메세지 기록 가져오기
1. client : 채팅방에 접속함 with room_id
2. server : room_id -> 채팅방 메세지 기록 리스트 조회
3. server : 채팅방 메세지 리스트 전송
4. 성공 : 리스트 0게 -> 없음 / 있으면 해당 사용자가 보낸 메세지, 아닌 메시지 다르게 보여주기
5. 실패 : 재접속

### 5. 채팅방 나가기
1. client : 나간다는 요청 with 필요한 정보
2. server : data를 통해 participants table에서 is_deleted true로 변경
3. server : 성공 여부 전달
4. 성공 (client) : 채팅방 aside로 이동
5. 실패 (client) : 에러 핸들링 (실패했어요 메세지 보여주는 거)

### 6. 에러 핸들링 ( 해봐야할 것 )
1. connect_error: 미들웨어 통과 실패, 네트워킹 접속(dns), throw new Error, ...

## 메세지

### 수신
1. server : 수신한 메시지 채팅방 모두에게 broadcating
2. client : 해당 메시지를 전역 상태에 추가
3. 성공 (client) : 채팅방 채팅 내역에 추가
4. 실패 (client) : 에러 핸들링 ( 재접속 )

### 발신
1. client : 발신할 메시지 전역상태에 저장 및 spinner
2. client : 메시지 및 roomId, userId 등 송신
3. server : 수신한 메시지 db에 저장
4. 성공 (client) : spinner 삭제
5. 실패 (client) : 재발신 버튼 추가

## 기타

### 사용자 접속 표시
1. client : 채팅방 aside 열 시, 채팅방 접속 인원

### 알림
=> 로그인 했을 경우 / 로그아웃일 경우 로직 분리가 필요해 보임. => erd 수정 필요
1. client : 마지막으로 읽은 메시지와 채팅방의 마지막 메시지가 다를 경우 header의 채팅 이미지에 알림 표시
2. client : 마지막으로 읽은 메시지와 채팅방의 마지막 메시지가 다를 경우 채팅방에 알림 표시

