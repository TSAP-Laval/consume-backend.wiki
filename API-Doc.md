# Consume API Routes




## User Resource



### `GET /api/me`

#### Headers

| Request Header | Value              |
| -------------- | ------------------ |
| X-Auth-Token   | JWT token string   |
| Content-Type   | "application/json" |



#### Output

**Coach** (TBD)

```json
{
  "": ""
}
```

**Player** (TBD)

```json
{
  "": ""
}
```

### `GET /api/me/matches`



#### Errors

| Error    | Cause                 | Resolution                        |
| -------- | --------------------- | --------------------------------- |
| HTTP/403 | No JWT Token supplied | Supply JWT Token                  |
| HTTP/401 | Invalid JWT Token     | Supply JWT Token of existing user |





### `GET /api/auth?username=USERNAME&password=PASSWORD`

#### Headers

| Request Header | Value              |
| -------------- | ------------------ |
| Content-Type   | "application/json" |

#### Output

```json
{
  "token": "JWT_TOKEN"
}
```



#### Errors

| Error     | Cause                                    | Resolution                               |
| --------- | ---------------------------------------- | ---------------------------------------- |
| HTTP/ 400 | `username` and/or `password` missing from query string | Provide `username` and `password` in query string |
| HTTP/ 401 | `username` and/or `password` do not match any user | Provide `username` and `password` of an existing user |



## Statistics



### `GET /api/stats/player/:player_id?	season=SEASON_ID&team=TEAM_ID`

#### Headers

| Request Header | Value              |
| -------------- | ------------------ |
| Content-Type   | "application/json" |
| X-Auth-Token   | JWT token string   |

#### URL Parameters

| Parameter | Value     | Description                              |
| --------- | --------- | ---------------------------------------- |
| season    | season_id | ID of the season for which to fetch the data (Defaults to current season) |
| team      | team_id   | ID of the team for which to fetch the data |

#### Output

```json
{
  "player_id": 1209319230910290,
  "firstname": "Ken",
  "lastname": "Bone",
  
  "team": {
    "id": 19839,
  	"name": "Tigres de Montréal"
  },
  "season": {
    "id": 12,
    "name": "2016-2017"
  },
  "matches": [
    {
      "match_id": 1923891283,
      "date": "2012-04-23T18:25:43.511Z",
      "opposing": "Other team name",
  	  "metrics": [
        {
  		  "id": 19283989182,
          "name": "Performance Score",
          "value": 14.6,
          "deviation": 1.15
        }
  	  ]
    },
    {
      "match_id": 1298391829,
      "date": "2012-04-23T18:25:43.511Z",
      "opposing": "Again Other Team",
  	  "metrics": [
        {
  		  "id": 19283989182,
          "name": "Performance Score",
          "value": 9.2,
          "deviation": 0.75
        }
  	  ]
    }
  ]
}
```



#### Errors

| Error     | Cause                                    | Resolution                               |
| --------- | ---------------------------------------- | ---------------------------------------- |
| HTTP/ 401 | Token is not for team coach or for the right player | Supply correct token                     |
| HTTP/ 403 | No JWT token supplied                    | Supply JWT token                         |
| HTTP/ 400 | URL parameter `team` not supplied        | Supply `team`                            |
| HTTP/ 404 | `player_id`, `season`, or `team` not found | Check `error` field of response for details |



### `GET /api/stats/match/:match_id`

#### Headers

| Request header | Value              |
| -------------- | ------------------ |
| Content-Type   | "application/json" |
| X-Auth-Token   | JWT token string   |



#### Output

```json
{
  "match_id": 1923891283,
  "date": "2012-04-23T18:25:43.511Z",
  "home": {
    "id": 192839123,
    "name": "Other Team",
    "players": [12938912839, 1928391823]
  },
  "visitor": {
    "id": 1892389123,
    "name": "Tigres de Montréal",
    "players": [912839128398, 89898111]
  },
  "players": [
    {
      "id": 193891283,
      "no": 12
    }
  ],
  "actions": [
    {
      "id": 19832,
      "type": {
        "nom": "tir",
        "description": "Tir au But"
      },
      "player_id": 912839128398,
      "is_valid": true,
      "x": 123.123123,
      "y": 192.102930,
      "home_score": 0,
      "adv_score": 2,
      "time": "18:25.511"
    }
  ]
}
}
```



#### Errors

| Error     | Cause                                    | Resolution                  |
| --------- | ---------------------------------------- | --------------------------- |
| HTTP/ 403 | No JWT token supplied                    | Supply JWT token            |
| HTTP/ 401 | JWT Token doesn't belong to a player on either teams or a coach | Supply correct token        |
| HTTP/ 404 | Match ID not found                       | Supply ID of existing match |



### `GET /api/stats/teams/:team_id`

#### Headers

| Request Header | Value              |
| -------------- | ------------------ |
| Content-Type   | "application/json" |
| X-Auth-Token   | JWT token string   |

#### Output

```json
{
  "id": 1298391823,
  "name": "Tigres de Montréal",
  "coach_id": 182938112,
  "players": [
    {
      "id": 1293812983,
      "firstname": "Ken",
      "lastname": "Bone",
      "metrics": [
        {
          "name": "Performance Score",
          "value": 12.8,
          "deviation": 1.125
        }
      ]
    }
  ],
}
```



#### Errors

| Error    | Cause                                    | Resolution                 |
| -------- | ---------------------------------------- | -------------------------- |
| HTTP/400 | No JWT token supplied                    | Supply JWT token           |
| HTTP/401 | JWT token supplied does not belong to a coach | Supply a coach JWT token   |
| HTTP/404 | Team ID not found                        | Supply ID of existing team |