백엔드에게 필요한 API 를 요청하기 위해, 요구사항을 정리하는 문서

자신이 어떤 HTTP 요청으로, 어떤 응답을 받고 싶은지 적어주시면 그대로 만들어 드립니다!

조회(GET), 추가(POST), 수정(PUT), 삭제(DELETE)

## `GET /match`

참가할 수 있는 게임 목록 조회

### Response

```txt
[
    {
 var home: String
 var away: String
 var Id: String // 이 때 Id는 유일해야 한다.
},{
 var home: String
 var away: String
 var Id: String // 이 때 Id는 유일해야 한다.
}
]
```

``` swift
class Match {
 var home: String
 var away: String
 var Id: String // 이 때 Id는 유일해야 한다.
}
```

away은 원정팀, home은 홈팀을 의미함

## `POST /match`

게임 입장 요청

### Body

```txt
{ Id: "GJ873D", // 예시 Match의 Id
  selectedTeam: "Captain"  //모든 팀의 이름은 유니크하다.
}
```
response 200, 400
200 -> 게임 상세 내용 요청
400 -> 다른 게임 선택.



# 요청 사항 정리 부탁드립니다.
게임 시작 : home 선택 시 수비부터.

## POST/progress/Id

### response body
``` swift
class MatchInfo {
 var scores: Score
 var strike: Int
 var ball: Int
 var outCount: Int
 var bases: [Bool] // 1 2 3 루 주자 유무
 var inningInfo: String // "2회초 수비"
 var pitcher: Player
 var batter: Player
 var pitcherInfo: [String] // ["ball","ball","strike"]
}
```

## GET/gameInfo/Id
``` swift
class GameInfo {
 var scores: Score
 var innings: Innings
 var awayPlayers: [Player]
 var homePlayers: [Player]
}

class Player {
 var name: String
 var plateAppearances: Int
 var hit: Int
 var out: Int
 var average: Int
}

class Score {
 var awayScore: Int
 var homeScore: Int
}

class Innings {
 var home: [Int]
 var away: [Int]
}
```