# 야구게임 6팀 API (8차)
* 배포 시간: 2020년 5월 15일 13시 45분
* API Swagger 확인: ```http://15.164.101.161:8080/swagger-ui.html```

## 배포 내역
### 주요 배포사항 (8차 배포)
* 이닝 교체 시 이전 이닝 종료가 되지 않는 버그 핫픽스

### 주요 배포사항 (7차 배포)
* SizeIncorrectException 핫픽스

### 주요 배포사항 (6차 배포)
* 코드스쿼드 멤버스 팀 추가

### 주요 배포사항 (5차 배포)
* GitHub OAuth2 로그인 기능
* 3스트라이크 시 아웃, 3아웃 시 이닝 교체, 3루수 있을 때 안타 시 점수 득점 기능 구현
	* 단, 9회 말 이후에도 계속 게임이 끝나지 않고 진행되니 이 부분은 클라이언트가 해결해야 함
* 이닝 전체 정보 가져올 때 현재 1루수, 2루수, 3루수 정보 가져오는 기능 구현
* 이닝 전체 정보 가져오는 링크 변경
* 선수 전체 정보 가져오기 기능 구현

## API 기능 명세
### 게임 시작 기능
* URL: ```15.164.101.161:8080/api/game/start/{gameId}```
* HTTP METHOD: GET
* 기능 설명: 사용자 2명이 로그인 되어 있어야 게임 시작이 가능하고, 그렇지 않으면 예외 처리를 진행합니다.
	* 현재 gameId 1번은 서버에서 가상으로 두 명의 사용자를 넣어두어 시작이 가능합니다.
	* 현재 gameId 2번은 ```사용자 등록기능```을 활용해야 시작이 가능합니다.
	* 게임을 처음으로 실행하는, 단 1회 때만 사용합니다.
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

### 게임 진행 기능
* URL: ```15.164.101.161:8080/api/game/proceed/{gameId}```
* HTTP METHOD: GET
* Response Body: PITCH 버튼에 대한 투구를 진행하는 API입니다.
	* 만약 위에서 start를 해주지 않는다면 다음과 같은 에러가 나올 것입니다.
	```
	{
      "body": "투구를 진행할 수 없는 게임입니다."
    }
	```
	* 만약 정상적으로 게임이 진행되면 다음과 같이 투구의 결과를 알려줍니다.
	```
	{
  		"body": {
    		"battingResult": "BALL"
  		}
	}
	```
* Remark: 게임 진행 기능은 현재 투구에 대한 최종 타자의 결과만 알려줍니다. 이에 따른 루수, 점수 등 변화를 알고 싶으시다면 별도의 API를 요청하셔야 합니다.
* Remark 2: 현재 1회 초만 플레이가 가능하며, 1회 초 이닝을 넘어 게임이 진행되지 않습니다. 또한, 1루수/2루수/3루수/안타/점수 정보도 제공되지 않습니다.

### 이닝 현황 정보기능 (5차 배포에서 /team/이 추가됨)
* URL: ```http://15.164.101.161:8080/api/game/info/team/{gameId}```
* HTTP METHOD: GET
* Response Body: 현재 이닝의 전체 정보를 알려주는 API입니다.
```
{
  "body": {
    "earlyInningList": [
      {
        "id": 1,
        "gameId": 1,
        "index": 1,
        "type": "EARLY",
        "score": 0,
        "end": false,
        "createdAt": "2020-05-14T17:46:14"
      }
    ],
    "lateInningList": [],
    "inningStatus": {
      "id": 1,
      "halfInningId": 1,
      "strike": 1,
      "ball": 0,
      "out": 0,
      "status": "1S 0B 0O"
    },
    "baseStatus": {
      "id": 1,
      "halfInningId": 1,
      "firstBase": false,
      "secondBase": false,
      "thirdBase": false
    }
  }
}
```
* Remark: ```first_base```가 1루수, ```second_base```가 2루수, ```third_base```가 3루수며 해당 루수에 선수가 있으면 true, 없으면 false를 반환합니다. 어떤 선수가 있는 지에 대한 정보는 보여주지 않습니다. 오로지 있느냐, 없느냐의 존재성만 판단합니다.

### 서버에 저장된 게임 정보 확인 및 게임 별 팀 정보기능 (5차 배포에서 /team/이 추가됨)
* URL: ```http://15.164.101.161:8080/api/game/info/team/{gameId}```
* HTTP METHOD: GET
* Response Body: 특정한 게임에 참여하는 팀 전체의 정보를 반환하는 기능입니다.
	* 처음 나오는 팀이 Away, 그 다음에 나오는 팀이 Home입니다.
* 현재 게임이 총 6개가 있습니다. 1부터 6까지 넣어보시면서 확인하세요.
```
{
  "body": [
    {
      "id": 1,
      "name": "BE HONUX", //Away
      "pitcherList": [
        {
          "id": 1,
          "teamId": 1,
          "name": "투수HONUX"
        }
      ],
      "batterList": [
        {
          "id": 2,
          "teamId": 1,
          "name": "타자1DION",
          "battingAverage": 0.333
        },
        {
          "id": 3,
          "teamId": 1,
          "name": "타자2JINIE",
          "battingAverage": 0.333
        },
        {
          "id": 4,
          "teamId": 1,
          "name": "타자3CORY",
          "battingAverage": 0.333
        }
      ]
    },
    {
      "id": 2,
      "name": "DOOSAN d home", //Home
      "pitcherList": [
        {
          "id": 5,
          "teamId": 2,
          "name": "투수JK"
        }
      ],
      "batterList": [
        {
          "id": 6,
          "teamId": 2,
          "name": "타자1DAVID",
          "battingAverage": 0.333
        },
        {
          "id": 7,
          "teamId": 2,
          "name": "타자2DELMA",
          "battingAverage": 0.333
        },
        {
          "id": 8,
          "teamId": 2,
          "name": "타자3XP",
          "battingAverage": 0.333
        },
        {
          "id": 9,
          "teamId": 2,
          "name": "타자4ALEX",
          "battingAverage": 0.333
        },
        {
          "id": 10,
          "teamId": 2,
          "name": "타자5HAMIL",
          "battingAverage": 0.333
        }
      ]
    }
  ]
}
```
### 이닝 교체 시 주의 사항
* N회 말에서 N+1회 초로 전환할 때, Proceed를 두 번 눌러주셔야만 N+1회 초의 투구를 시작합니다.
	* 예를 들어, 6회 말이 끝났을 때 Proceed를 한 번 누르면 7회 초가 생성됩니다. 이후에 한 번 더 Proceed를 누르면 7회 초의 투구가 시작됩니다.
* 현재 알 수 없는 비즈니스 로직 상의 이유로 N회 말에서 N+1회 초로 전환될 때 N회 말이 끝나지 않아서 오류가 나타납니다. 현재 수정 중입니다.

## 아래는 구현하지 않아도 작동이 가능합니다.

### JWT 토큰 취득 기능
* URL: ```http://15.164.101.161:8080/api/oauth/token```
* HTTP METHOD: GET
* 기능 설명: user email 을 가져오기 위한 jwt token 을 만듭니다
* Return: set-cookie 와 Authrization 에 jwt token 을 전달해줍니다

### 사용자 로그인 기능
* URL: ```http://15.164.101.161:8080/api/game/join/{gameId}?teamType={teamType}```
* HTTP METHOD: GET
* 기능 설명: jwt Token 으로 로그인을 처리합니다
* Request Parameter  

- Header 의 Authrization 필드에 아래와 같이 jwt Token 을 전달합니다
```
Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJEYW4iLCJpYXQiOjE1ODk0NDMwNTAsImV4cCI6MTU4OTQ0NjY1MCwiZW1haWwiOiJjaG9pODYwOEBnbWFpbC5jb20iLCJwcmltYXJ5Ijp0cnVlLCJ2ZXJpZmllZCI6dHJ1ZSwidmlzaWJpbGl0eSI6InByaXZhdGUifQ.wd_ChSWQkLIdedZEd9pCPgllxlDYgTPt_27LH-r5SIY
```
```
teamType=AWAY or HOME
```