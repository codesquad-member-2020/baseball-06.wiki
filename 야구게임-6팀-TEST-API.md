## 야구게임 6팀 테스트 API (2차)
* 배포 시간: 2020년 5월 13일 19시 00분
* API Swagger 확인: ```http://15.164.101.161:8080/swagger-ui.html```

### 게임 시작 기능
* URL: ```15.164.101.161:8080/api/game/start/{gameId}```
* HTTP METHOD: GET
* 기능 설명: 사용자 2명이 로그인 되어 있어야 게임 시작이 가능하고, 그렇지 않으면 예외 처리를 진행합니다.
	* 현재 gameId 1번은 서버에서 가상으로 두 명의 사용자를 넣어두어 시작이 가능합니다.
	* 현재 gameId 2번은 서버에서 가상으로 두 명의 사용자를 넣어두지 않아 시작이 불가능합니다.
* Response Body:
#### 게임이 정상적으로 실행된 경우 (사용자 2명이 모두 로그인한 경우)
```
{
  "body": null
}
```

#### ERROR (사용자 중 1명 또는 2명이 로그인하지 않은 경우)
```
{
  "body": "유저가 아직 참여하지 않았습니다."
}
```

### 게임 홈 팀 및 어웨이 팀 선수 정보 확인 기능
* URL: ```15.164.101.161:8080/team```
* HTTP METHOD: GET
* Response Body: 현재 DB 상에 들어간 정보가 아니고, 서버가 돌아갈 때 메모리에 변수로 저장된 상태이므로 id가 없습니다.
	* 참고로, 투수는 현재 battingAverage(타율)이 null인 상태입니다. 추후 개선 논의가 가능합니다.
```
{
  "body": {
    "away": {
      "id": null,
      "name": "away",
      "pitcherList": [
        {
          "id": null,
          "name": "away투수 ",
          "battingAverage": null
        }
      ],
      "batterList": [
        {
          "id": null,
          "name": "away타자0",
          "battingAverage": 0.122
        },
        {
          "id": null,
          "name": "away타자1",
          "battingAverage": 0.122
        },
        {
          "id": null,
          "name": "away타자2",
          "battingAverage": 0.122
        }
      ]
    },
    "home": {
      "id": null,
      "name": "home",
      "pitcherList": [
        {
          "id": null,
          "name": "home투수 ",
          "battingAverage": null
        }
      ],
      "batterList": [
        {
          "id": null,
          "name": "home타자0",
          "battingAverage": 0.122
        },
        {
          "id": null,
          "name": "home타자1",
          "battingAverage": 0.122
        },
        {
          "id": null,
          "name": "home타자2",
          "battingAverage": 0.122
        }
      ]
    }
  }
}
```

### 타자 플레이 기능
* URL: ```15.164.101.161:8080/dev/dotest```
* HTTP METHOD: GET
* Response Body:
	* 현재 1회 초만 플레이가 가능합니다. 1번 타자와 1번 투수만 플레이하며, 안타/아웃 시에도 타자는 교체되지 않습니다.
	* battingResult에는 STRIKE, BALL, OUT, HIT, END가 있습니다.
	* END는 3 OUT이 되어 공수가 전환된다는 표현으로, ```0S 0B 0O``` 로 초기화됩니다.
```
{
  "body": {
    "battingResult": "STRIKE",
    "inningStatus": "2S 0B 0O"
  }
}
```






