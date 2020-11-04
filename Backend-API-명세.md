## 로그인/회원가입(auth)



## 이슈목록(issues)
|   의도   | method |     URL     |                     query params                    | request(body) |     response(body)    |
|:--------:|:------:|:-----------:|:---------------------------------------------------:|:-------------:|:---------------------:|
| 전체조회 |   GET  | /api/issues |                          -                          |       -       |          (1)          |
| 조건조회 |   GET  | /api/issues | ?isOpen=true&author=junsu&label=iOS&milestone=1주차 |       -       |          (2)          |
|   추가   |  POST  | /api/issues |                          -                          |      (3)      | {"message":"success"} |
|   수정   |   PUT  | /api/issues |                          -                          |      (4)      | {"message":"success"} |
|   삭제   |   DEL  | /api/issues |                          -                          |      (5)      | {"message":"success"} |

<details>
<summary> (1) </strong> </summary>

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

## Comment

| 의도 | method | URL | query params | request(body) | response(body) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 전체조회 | GET | /api/comments | ?issueId=1 | - | (1) |
| 추가 | POST | /api/comments | - | (2) | `{"message": "success"}` |
| 수정 | PUT | /api/comments | - | (3) | `{"message": "success"}` |
| 삭제 | DELETE | /api/comments | - | (4) | `{"message": "success"}` |

<details>
<summary> (1) </summary>

```json
[
    {
        "id": 1,
        "description": "레이블 전체 목록을 볼 수 있는게 어떨까요(수정)",
        "createdAt": "2020-11-03T04:35:19.000Z",
        "updatedAt": "2020-11-03T11:59:29.000Z",
        "UserId": 1,
        "IssueId": 1
    },
    {
        "id": 2,
        "description": "긍정적인 기능이네요",
        "createdAt": "2020-11-03T04:35:19.000Z",
        "updatedAt": "2020-11-03T04:35:19.000Z",
        "UserId": 2,
        "IssueId": 1
    }
]
```
</details>

<details>
<summary> (2) </summary>

```json
{
  "description": "두번째 이슈입니다",
  "UserId": 1,
  "IssueId": 2
}
```
</details>

<details>
<summary> (3) </summary>

```json
{
  "id": 1,
  "description": "레이블 전체 목록을 볼 수 있는게 어떨까요(수정)"
}
```
</details>

## 사용자(User)

## 라벨(Label)

| 의도 | method | URL | query params | request(body) | response(body) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 전체조회 | GET | /api/labels | - | - | (1) |
| 추가 | POST | /api/labels | - | (2) | `{"message": "success"}` |
| 수정 | PUT | /api/labels | - | (3) | `{"message": "success"}` |
| 삭제 | DELETE | /api/labels | - | (4) | `{"message": "success"}` |

<details>
<summary> (1) </summary>

```json
[
    {
        "id": 1,
        "title": "enhancement",
        "description": "New feature or request",
        "color": "#000000",
        "backgroundColor": "#a2eeef"
    },
    {
        "id": 2,
        "title": "bug",
        "description": "Something isn't working",
        "color": "#FFFFFF",
        "backgroundColor": "#d73a4a"
    },
    {
        "id": 3,
        "title": "documentation",
        "description": "Improvements or additions to documentation",
        "color": "#FFFFFF",
        "backgroundColor": "#0075ca"
    }
]
```
</details>

<details>
<summary> (2) </summary>

```json
{
  "title": "BE",
  "description": "Backend",
  "color": "#000000",
  "backgroundColor": "#05932e"
}
```
</details>

<details>
<summary> (3) </summary>

```javascript
{
  "id": 1,
  "title": "BE", // Optional
  "description": "Backend", // Optional
  "color": "#000000", // Optional
  "backgroundColor": "#05932e" // Optional
}
```
</details>

<details>
<summary> (4) </summary>

```
{
  "id": 1,
}
```
</details>


## 마일스톤(Milestone)

| 의도 | method | URL | query params | request(body) | response(body) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 전체조회 | GET | /api/milestones | - | - | (1) |
| 추가 | POST | /api/milestones | - | (2) | `{"message": "success"}` |
| 수정 | PUT | /api/milestones | - | (3) | `{"message": "success"}` |

<details>
<summary> (1) </summary>

```json
[
    {
        "id": 1,
        "title": "1주차 - Web",
        "description": "1주차 Web Milestone",
        "dueDate": "2020-10-30T00:00:00.000Z",
        "isDeleted": false,
        "createdAt": "2020-11-03T04:35:19.000Z",
        "updatedAt": "2020-11-03T06:27:42.000Z"
    },
    {
        "id": 2,
        "title": "1주차 - iOS",
        "description": "1주차 iOS Milestone",
        "dueDate": "2020-10-30T00:00:00.000Z",
        "isDeleted": false,
        "createdAt": "2020-11-03T04:35:19.000Z",
        "updatedAt": "2020-11-03T04:35:19.000Z"
    },
]
```
</details>

<details>
<summary> (2) </summary>

```json
{
  "id": 1,
  "title": "2주차 - Web",
  "description": "2주차 Web Milestone",
  "dueDate": "2020-12-30T00:00:00.000Z",
  "isDeleted": false
}
```
</details>

<details>
<summary> (3) </summary>

```json
{
  "title": "2주차 - Web",
  "description": "2주차 Web Milestone",
  "dueDate": "2020-12-30T00:00:00.000Z",
  "isDeleted": false
}
```
</details>

<details>
<summary> (4) </summary>

```json
{
  "id": 1
}
```
</details>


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
