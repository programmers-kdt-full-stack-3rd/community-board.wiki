# 채팅방

- 에러 핸들링 : 에러 메시지 보여주고 로그아웃(local storage 비우기) + 로그인 페이지로 이동

### 0. 로그인 시 소켓 연결

1. client(이미 개발됨) : 로그인 성공 → zustand state 바뀜 + token 생성됨 + 로그인한 페이지로 이동함
2. client : zustand state.isLogin === true → 소켓 연결하도록 useEffect를 APP.TSX에 추가하기
3. 로그인 시 소켓 연결 (access token 보냄)
4. server
    - socket.handshake.headers.cookie ( 쿠키 데이터 - token )
    - io.use : token 디코드 하는 미들웨어 등록
    - 미들웨어를 통해서 인증 및 인가 확인 → userId 얻음
    - key : userId, value : [socket.id](http://socket.id/) 로 Map에 저장
        - users[userId] = [socket.id](http://socket.id/)
        - 이미 있다면 덮어쓰기
5. 성공 (client) : 로그인한 페이지로 이동
6. 실패 (client) : socket.on 콜백 함수에서 에러 핸들링
7. 기존 서버
    - 로그인 하면 토큰 2개를 줌
    - 이후, 로그인이 필요한 요청에 대해서 토큰 검사를 미들웨어로 함
    - 토큰 검사 결과, access가 만료되면 refresh로 자동으로 재발급함
    - refresh 토큰을 그냥 ㅎㅎ 보내는 걸로하고
    - 에러 발생 (토큰이 없거나 만료 ) → disconnect
    - 에러 핸들링
    
    ---
    

### 1. 채팅방 생성

1. client : 채팅방 생성 모달에서 ICreateRoomRequest와 함께 요청
2. server : 받은 data로 채팅방 생성 (DB에 추가)
3. server : ICreateRoomResponse 보냄
4. 성공 (client) : ICreateRoomResponse.roomId를 사용해서 해당 채팅방으로 이동 
5. 실패 (client) : 에러 핸들링 ()

### 2. 채팅방 검색

1. client : IReadRoomRequest (is_search :true, keyword : not null)

(is_search ===true and keyword === null > 요청 버튼 활성화 x)

1. server : keyword가 포함된 채팅방 리스트를 DB에서 조회함
2. server : 채팅방 리스트 전송 (0개여도 전송)
3. 성공 (client) : 리스트 0 개 -> 없음 / 있으면 pagenation으로 리스트 보여주기
4. 실패 (client) : 에러 핸들링

@ pagenation : {index (default 0) , perPage (default 5)} -> 혹시 반응형 할거면 수정하는 기능 넣기

### 3. 내 채팅방 조회

1. client : IReadRoomRequest (is_search : false  keyword: null)
    
    ( page: 0 ( default ) , perPage: 5 ( default ) )
    
2. server : 토큰을 디코드하여 user_id가 들어가 있는 채팅방 리스트를 DB에서 조회함
    - userRoom 매핑 ( userRooms : sessionId => [room.id](http://room.id/)[] )
3. server : 참가한 채팅방에 join room
4. server : 채팅방 리스트 전송 (0개여도 전송)
5. server : room에 접속한 모두에게 접속한 인원 수 broadcasting

( io.sockets.adapter.rooms.get(room) : room에 연결된 클라이언트 소켓에 대한 Set )

1. 성공 (client) : 리스트 0 개 -> 없음 / 있으면 pagenation으로 리스트 보여주기
2. 실패 (client) : 에러 핸들링

@ pagenation : {index (default 0) , perPage (default 5)} -> 혹시 반응형 할거면 수정하는 기능 넣기

### 4. 채팅방 메세지 기록 가져오기

1. client : 채팅방 접속하면서 IReceiveMessageLogsRequest 함께 보내기
2. server : Request.room_id -> 채팅방 메세지 기록 리스트 조회
3. server : 이 때, 본인 메세지인지 아닌지 구분해서 is_mine 넣어주기
4. server : 메시지의 user_id === 0 이면 시스템 메세지로 구분

 (users table에 id 0 인 시스템 데이터 임시로 넣기 - 안해도 됨)

1. server : 채팅방 메세지 리스트 IReceiveMessageLogsResponse 전송
2. 성공 : 리스트 0개-> 없음 / 있으면 해당 사용자가 보낸 메세지, 아닌 메시지 다르게 보여주기
3. 실패 : 에러 핸들링

### 5. 채팅방 입장

1. client : IJoinRoomRequest (roomId: not null)
2. server : socket.join(roomId) 
3. server :  emit
    1. 테이블 participants 에 user.id가 X → IJoinRoomResponse → to(roomId).emit(”xxx님이 입장했습니다.”)
    2. 테이블 participants 에 user.id가 O → emit 존재 없음.
4. 성공 : 해당 채팅으로 이동.
5. 실패 : 에러핸들링.

### 6. 채팅방 나가기

1. client : ILeaveRoomRequest (roomId : not null)
2. server : roomId를 통해 participants table에서 is_deleted = true로 변경
3. server : 성공 여부 전달
    - 다시 들어가려함 : 이미 테이블에는 있으니까 중복 걸림
    - 못들어가게 하기 (메세지 전송)
4. 성공 (client) : 채팅방 aside로 이동
5. 실패 (client) : 에러 핸들링 - 실패했어요 메세지 보여주는 거

## 메세지

### 수신

1. server : 수신한 메시지 채팅방 모두에게 broadcating
2. client : 해당 메시지를 전역 상태에 추가
3. 성공 (client) : 채팅방 채팅 내역에 추가
4. 실패 (client) : 에러 핸들링 ( 재접속 )

### 발신

1. client 
    1. 발신할 메시지 chatState.메세지[roomId]에 추가
    2. spinner 돌리기
2. client : SendMessageRequest 등 송신
3. server : 수신한 메시지 db에 저장
4. 성공 (client) : spinner 삭제
5. 실패 (client) : 재발신 버튼 추가

## 기타 (보류)

### 사용자 접속 표시 → 보류

1. client : 채팅방 aside 열 시, 채팅방 접속. 인원

### 알림 → 보류

1. 사용자가 로그인 상태
    1. server : 누군가 메세지를 보냄
    2. server : 해당 채팅방에 broadcast (여기까진 메세지 송/수신 기존 로직과 동일)
    3. server : roomId -> participants DB에 접근 -> 방에 속한 사람들 list 가져옴
    4. server : 아래 코드 예시처럼 방에 속한 사람들에게 emit 함
    ```ts
    participants.forEach((participant)=>{
        socket.to(participant.userId).emit();
    });
    ```
    5. client : 위 emit을 on 하면 채팅 버튼 우측 상단에 빨간 점을 렌더링 해서 간접적으로 알림

=> 로그인 했을 경우 / 로그아웃일 경우 로직 분리가 필요해 보임. => erd 수정 필요