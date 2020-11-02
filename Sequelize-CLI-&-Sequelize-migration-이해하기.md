## Migration이란?

### up, down


## Sequelize-CLI는 무엇을 해주는가?



## Local에 development DB 세팅하기

## DB 작업과정

### 개별 Model 정의
1:1, 1:N, M:N 관계가 설정되지 않은 개별 Model 들을 정의합니다. Foreign Key 제약과 Column이 아직 세팅되어 있지 않습니다. 

```npx sequelize-cli model:generate --name User --attributes userName:string,password:string,profile:string,authType:string,isDeleted:boolean```

```npx sequelize-cli model:generate --name Issue --attributes title:string,isOpen:boolean,isDeleted:boolean,preview:string```

```npx sequelize-cli model:generate --name Comment --attributes description:string```

```npx sequelize-cli model:generate --name Label --attributes title:string,description:string,color:string,backgroundColor:date,isDeleted:boolean```

```npx sequelize-cli model:generate --name Milestone --attributes title:string,description:string,dueDate:date,isDeleted:boolean```

models 폴더에 모델 파일들이 생성되며, 테이블을 실제로 DB에 만들어주기 위한 migration 파일들이 생성됩니다.
 
![migration_models](https://i.imgur.com/DJQgNkT.png)

Sequelize-CLI의 db:migrate 명령어를 사용하여, migration 파일들을 모두 development DB에 반영합니다. 현재 모든 migration 파일이 미반영 상태이기 때문에, 정의된 순서대로 모든 migration 파일들이 실행됩니다. 

```npx sequelize-cli db:migrate```

local에 설정한 development DB에 실제로 테이블들이 생성된 것을 확인할 수 있습니다. 

![dev_db_tables](https://i.imgur.com/ZPXjWHX.png)

### 1:1 관계 정의
현재 ERD 상 1:1 association이 존재하지 않으므로 생략합니다. 1:N 관계와 설정방법이 동일하며, 양쪽 테이블이 동등하므로 한쪽을 선정해서 다른쪽 테이블의 id를 Foreign Key로 정의해주면 됩니다. 

### 1:N 관계 정의
1:N 관계의 경우, N쪽의 table에서 1쪽 table의 key 값을 foreign key로 테이블에 추가하는 것으로 표현합니다. ERD에서 User와 Issue의 관계(author)를 예시로 사용하도록 하겠습니다. 

1. 양쪽 model 파일에서 association(hasMany, belongsTo)을 선언하기
- models/user.js


- models/issue.js


2. Migration 파일을 통해 1:N에서 N쪽의 model에 Foreign Key Column을 추가하기
- up

![oneToMany_up](https://i.imgur.com/KdNUuQW.png)

- down

![oneToMany_down](https://i.imgur.com/3TN3HW6.png)

### M:N 관계 정의
M:N 관계의 경우, 양쪽 테이블의 key를 복합키로 가지는 새로운 테이블을 추가하는 것으로 표현합니다. ERD에서 User와 Issue의 관계(assignees)를 예시로 사용하도록 하겠습니다. 

1. 양쪽 model 파일에서 association(belongsToMany)을 선언하기
- models/user.js


- models/issue.js


2. Migration 파일을 통해 junction table(M:N을 표현하는 테이블)을 생성하기
- up

![manyToMany_up](https://i.imgur.com/60fBFcw.png)

- down

![manyToMany_down](https://i.imgur.com/Y9PmTbF.png)

## 참고자료
- https://medium.com/@andrewoons/how-to-define-sequelize-associations-using-migrations-de4333bf75a7

