## 로그인/회원가입

## 이슈목록

| 의도 | method | URL | query params | request(body) | response(body) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 전체조회 | GET | /api/issues | - | - | |
| 조건조회 | GET | /api/issues | `?isOpen=true&author=junsushin&label=iOS&milestone=1주차iOS` | - | |
| 추가 | POST | /api/issues | - | | `{"message": "success"}` |
| 수정 | PUT | /api/issues | - | | `{"message": "success"}` |
| 삭제 | DELETE | /api/issues | - | | `{"message": "success"}` |

<details>
<summary> 이슈목록 전체조회 json <strong>GET /api/issues</strong> </summary>

```json
{
  "issues" : [
    {
      "id": 1,
      "title": "issue1",
      "preview": "",
      "milestone": "1주차 마일스톤",
      "labels": [
        {
          "title": "iOS",
          "color": "#111111",
          "background-color": "#222222"
        }
      ],
      "author": "junsu",
      "assignees": [
        {
          "name": "santa",
          "img:": "xxx.png"
        }
      ],
      "isOpen": true,
      "createdAt": "2019-10-27 19:11:24"
    },
    {
      "id": 2,
      "title": "issue2",
      "preview": "",
      "milestone": "1주차 마일스톤",
      "labels": [
        {
          "title": "FE",
          "color": "#222222",
          "background-color": "#111111"
        }
      ],
      "author": "passwd10",
      "assignees": [
        {
          "name": "santa",
          "img:": "xxx.png"
        }
      ],
      "isOpen": true,
      "createdAt": "2019-10-29 4:11:24"
    }
  ]
}
```
</details>

## 이슈상세

- /api/comments
- /api/users

## User

## Label

- /api/labels

## Milestone

- /api/milestones

## 기타 데이터

```json
// POST 성공
Header Status Code: 200
{
  "message": "insert success"
}

Header Status Code: 4~ 5~
// POST 에러
{
  "message": "same name already exists"
}

// GET users
{
  "users": [
    {
      "name": "santa",
      "img": "xxx.png",
    }
  ]
}

// GET labels 이름중복 X
{
    "labels": [
      {
        "title": "iOS",
        "color": "#111111",
        "background-color": "#222222"
      },
      {
        "title": "frontEnd",
        "color": "#111111",
        "background-color": "#222222"
      },
      {
        "title": "backEnd",
        "color": "#111111",
        "background-color": "#222222"
      }
    ]
}

// GET milestones 이름중복 X
{
  "milestones": ["1주차 마일스톤", "2주차 마일스톤"]
}
```
