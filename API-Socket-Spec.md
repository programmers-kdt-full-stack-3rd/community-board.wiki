# 이벤트 (Socket 명세)

@ 모든 요청에서 token을 보냄

## 1. 로그인 (커뮤니티 로그인)

- event: connection
- 로그인 시 사용자 세션 활성화 ( mem )
- on: server

## 2. 채팅방 조회

- event: get_rooms
- 키워드를 포함하는 채팅방 리스트 조회
- 현재 사용자가 참여 중인 채팅방 리스트 조회

### client -> server

- emit: client
- on: server
- data

```tsx
interface IReadRoomRequest {
	  page : number,
    perPage : number,
    is_search : boolean, // true : 채팅방 검색 , false : 내 채팅방 조회
    keyword : string | null
}

request : IReadRoomRequest
```

### server -> client

- emit: server
- on: client
- data

```tsx
interface IRoomHeader {
		roomId: string;
		title: string;
		lastMessage: string;
		lastChatTime: Date;
		participantNum: number; // 채팅방에 속한 사람들
		curNum: number; // 현재 접속 중인 사람들
}

interface IReadRoomResponse {
	totalRoomCount : int,
	roomHeaders : IRoomHeader[]
}

response : IReadRoomResponse

```

## 3. 채팅방 생성

- event: create_room
- 새로운 채팅방 생성

### client -> server

- emit: client
- on: server
- data

```tsx
interface ICreateRoomRequest {
	title: string;
	is_private : boolean; // true면 password 사용하는 로직
	password : string | null;
}

request : ICreateRoomRequest
```

### server -> client

- emit: server
- on: client
- data

```tsx
interface ICreateRoomResponse {
	roomId: string; // -> 해당 채팅방으로 이동에 사용함
}

request : ICreateRoomResponse
// 채팅방 생성 -> 자동 채팅방 이동 -> 생성 메세지 보여주기
```

## 4. 메시지 전송

- event: send_message
- 메시지 전송

### client -> server

- emit: client
- on: server
- data

```tsx
interface ISendMessageRequest {
	roomId: string;
	nickname: string;
	message: string;
	created_at: Date;
}

request : ISendMessageRequest
```

### server -> client

- emit: server
- on: client
- data

```tsx
// TODO : 만들어보고 success가 필요없으면 Response interface 삭제
interface ISendMessageResponse {
	success : boolean
	// 성공 -> 스피너 해제
}

request : ISendMessageResponse
```

## 5. 메시지 수신

- event: receive_message
- 다른 사용자들의 메세지 받기
- 메시지 수신

### server -> client

- emit: server
- on: client
- data

```tsx
// DB -> DTO (user_id가 같으면 is_mine === true)
interface IMessage {
	roomId: string; 
	nickname: string;
	message: string;
	created_at: Date;
	is_mine : boolean; // 내 메세지임?
	is_system : boolean; // 시스템 메세지임?
}

interface IReceiveMessageResponse {
	message : IMessage
}

response : IReceiveMessageResponse
```

## 6. 채팅방 메세지 기록 가져오기

- event: receive_message_logs
- 채팅방에 들어감 → 해당 채팅방의 메세지 기록을 가져옴

### client -> server

- emit: client
- on: server
- data

```tsx
interface IReceiveMessageLogsRequest {
	roomId: string;
}
```

### server -> client

- emit: server
- on: client
- data

```tsx
// DB -> DTO (user_id가 같으면 is_mine === true)
interface IMessage {
	roomId: string; 
	nickname: string;
	message: string;
	created_at: Date;
	is_mine : boolean; // 내 메세지임?
	is_system : boolean; // 시스템 메세지임?
}

interface IReceiveMessageLogsResponse {
	messages : IMessage[]
}

response: IReceiveMessageLogsResponse
```

## 7. 채팅방 입장

- event: join_room
- 채팅방 입장

### client → server

- emit: client
- on: server
- data

```tsx
interface IJoinRoomRequest {
	roomId: string
}
```

### server → client (처음 입장,  participants Table에 X)

상태 메세지

- emit: server
- on: client
- data

```tsx
interface IJoinRoomResponse {
	message: string
}
```

### server → client

채팅방 타 유저들에게 브로드캐스팅

- emit
- on
- data

```tsx
interface IJoinUserResponse {
	roomId: string;
	nickname: string;
	message: string;
  created_at: Date;
}
```

### server → client (기존 입장,  participants Table에 O)

- on: X
- emit: X
- event : X

## 8. 채팅방 나가기

- event: leave_room
- 채팅방 나가기

### client -> server

- emit: client
- on: server
- data

```tsx
interface ILeaveRoomRequest {
	roomId: string
}
```

### server -> client

상태 메시지

- emit: server
- on: client
- data

```tsx
interface ILeaveRoomResponse {
	message: string
}
// 나가기 요청 -> 성공 -> 메세지 보여주기 (확인 onClick=>{채팅방 aside로 이동})
```

### server -> client

채팅방 타 유저들에게 브로드캐스팅

- emit: server
- on: client
- data

```tsx
interface ILeaveUserResponse {
	roomId: string;
	nickname: string;
	message: string;
	created_at: Date;
}
// 다른 사람이 나가기 함 -> 시스템 메세지 보여주기
```

# 9. Zustand Chat State

내 채팅방 리스트 : IRoomHeader[]

채팅방 별 메세지 리스트 : { 채팅방 id : IMessage[] }

action : 채팅방 리스트 수정, 메세지 리스트 수정