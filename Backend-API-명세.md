## issues

URL: /issues

### GET
- IssueList에 필요한 데이터 전체 가져오기
- URL queryString으로 필터와 검색 조건을 전달
- URL 예시: /issues?q=is:open author:junsushin-dev label:enhancement milestone:"이슈 생성 화면까지 만들기 " assignee:junsushin-dev 
- URL 예시(escaped): /issues?q=is%3Aopen+author%3Ajunsushin-dev+label%3Aenhancement+milestone%3A"이슈+생성+화면까지+만들기+"+assignee%3Ajunsushin-dev
- JSON 예시
```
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

### POST

### PUT

### DELETE


// 임시 
## 기타 데이터 JSON
```
// POST 성공
Header Status Code: 200
{
  message: 'insert success'
}

Header Status Code: 4~ 5~
// POST 에러
{
  message: 'same name already exists'
}

// GET users
{
  users: [
    {
      name: "santa",
      img: "xxx.png",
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

## Comments (이슈상세페이지에서 사용)

### 이슈의 comment 전부 가져오기 : Get `api/comments?issueId=1`
### comment 추가하기 : Post `api/comments`
### comment 수정하기 : Put `api/comments`
