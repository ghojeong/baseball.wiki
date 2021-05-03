백엔드에게 필요한 API 를 요청하기 위해, 요구사항을 정리하는 문서

자신이 어떤 HTTP 요청으로, 어떤 응답을 받고 싶은지 적어주시면 그대로 만들어 드립니다!

조회(GET), 추가(POST), 수정(PUT), 삭제(DELETE)

## `GET /games`

참가할 수 있는 게임 목록 조회

### Response

```txt
[
    { homeTeam: "Captin", awayTeam: "Marvel" }
]
```

awayTeam 은 원정팀, homeTeam 은 홈팀을 의미함

## `POST /games`

참가할 수 있는 게임을 목록에 추가

### Body

```txt
{ homeTeam: "Captin", awayTeam: "Marvel" }
```
