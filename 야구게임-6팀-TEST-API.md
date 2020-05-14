## 야구게임 6팀 테스트 API (3차)
* 배포 시간: 2020년 5월 14일 15시 00분
* API Swagger 확인: ```http://15.164.101.161:8080/swagger-ui.html```

### 주요 배포사항 (3차 배포)
스트라이크 횟수가 3을 초과하는 버그 수정
Swagger의 CORS 에러 수정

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

### 게임 현황 정보기능
* URL: ```http://15.164.101.161:8080/api/game/info/{gameId}```
* HTTP METHOD: GET
* Response Body: 현재 이닝의 전체 정보를 알려주는 API입니다.
	* 현재 1루수, 2루수, 3루수에 대한 정보는 보여주지 않습니다.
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
        "createdAt": [
          2020,
          5,
          13,
          10,
          14,
          20
        ]
      }
    ],
    "lateInningList": [],
    "inningStatus": {
      "id": 1,
      "halfInningId": 1,
      "strike": 0,
      "ball": 1,
      "out": 0,
      "status": "0S 1B 0O"
    }
  }
}
```

### Get JWT token
* URL: ```http://15.164.101.161:8080/api/oauth/token```
* HTTP METHOD: GET
* 기능 설명: user email 을 가져오기 위한 jwt token 을 만듭니다
* Return: set-cookie 와 Authrization 에 jwt token 을 전달해줍니다

### 사용자 로그인
* URL: ```http://15.164.101.161:8080/api/game/join/{gameId}?teamType={teamType}```
* HTTP METHOD: GET
* 기능 설명: jwt Token 으로 로그인을 처리합니다
* Request Parameter  
Header 의 Authrization 필드에 아래와 같이 jwt Token 을 전달합니다
```
Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJEYW4iLCJpYXQiOjE1ODk0NDMwNTAsImV4cCI6MTU4OTQ0NjY1MCwiZW1haWwiOiJjaG9pODYwOEBnbWFpbC5jb20iLCJwcmltYXJ5Ijp0cnVlLCJ2ZXJpZmllZCI6dHJ1ZSwidmlzaWJpbGl0eSI6InByaXZhdGUifQ.wd_ChSWQkLIdedZEd9pCPgllxlDYgTPt_27LH-r5SIY
```
```
teamType=AWAY 또는 HOME
userEmail= 사용자의 이메일(추후 배포에서는, JWT 토큰)
```
* Remark: 2번 게임을 실행하기 위해서는 사용자 등록 기능을 활용하여야 합니다.