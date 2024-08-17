## DTO

1. Message
- 설명 : 채팅 하나가 가지고 있는 정보
```ts
IMessage {
	roomId : string // 방 번호
	nickname : string // 보낸 사람 이름
	message : string // 채팅 내용
	created_at : Date // 생성 시간
	is_mine : boolean -> true : 내 메세지
	is_system : boolean -> true : 시스템 메세지
}
```

2. RoomHeader
- 설명 : 채팅방 정보
```ts
IRoomHeader {
	roomId : string // 방 번호
	title : string // 채팅방 이름
        totalMembersCount : number // 채팅방 멤버 수
        liveRoomInfo : ILiveRoomInfo // 소켓을 통해 실시간으로 바뀌는 정보
}
```

3. LiveRoomInfo
- 설명 : 소켓을 통해 실시간으로 바뀌는 방의 정보
```ts
ILiveRoomInfo {
        lastMessage : IMessage or string // 채팅방의 마지막 메세지
	curNum : number // 현재 접속한 사용자 수
	newMessages : number // 새로운 채팅 수
}
```
## Request, Response Interface

### 1. 방 생성
- Request
```ts
ICreateRoomRequest {
    title : string // 채팅방 제목
    isPrivate : boolean // true -> 비밀 방
    password : string // 방 비밀번호 (null 허용)
}
```
- Response
```ts
ICreateRoomResponse {
    roomId : string // 생성된 방 번호
}
```

### 2. 채팅방 검색
- Request
```ts
IReadRoomRequest {
    page : number // 현재 페이지 (default 0)
    perPage : number // 한 페이지 당 보여줄 채팅방 개수
    isSearch : boolean // true -> 검색, false -> 내 채팅방 조회
    keyword : string // 방 비밀번호 (null 허용)
}
```
- Response
```ts
IReadRoomResponse {
    roomId : string // 생성된 방 번호
}
```

### 3. 채팅방 가입
- Request
```ts
IJoinRoomRequest {
    roomId : string // 가입 할 채팅방 번호
    password : string // 방 비밀번호 (null 허용)
}
```
- Response
```ts
IJoinRoomResponse {
    roomId : string // 가입 된 채팅방 번호
}
```

### 4. 채팅방 Message Log 조회
- Request
```ts
IGetRoomMessageLogsRequest{
    roomId : string // 해당 방 번호
}
```
- Response
```ts
IGetRoomMessageLogsResponse{
    messageLogs : IMessage[] // 채팅 로그
}
```

### 5. 채팅방 탈퇴 (response x)
- Request
```ts
ILeaveRoomRequest{
    roomId : string // 해당 방 번호
}
```
