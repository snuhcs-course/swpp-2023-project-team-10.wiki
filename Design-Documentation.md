# Software Development Principles and Practice 2023

### Product : Calendy

### Team 10 : Jajuboja (자주보자)

# Design & Documentation

**Rev. 2023/10/08 17:25 ver 1.0** 

- Initial creation

## System Design

### System Architecture
![image](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/78092728/34a48b09-45b2-473a-a005-71528d929367)

### Class Diagrams

[Class Diagrams figma](https://www.figma.com/file/rOKzNxNPedRaR2C9YD7tlc/Class-Diagram-Template-(Community)?type=whiteboard&node-id=1%3A47&t=SvrxN9rCZYornm9u-1)
![image](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/78092728/c04c149c-fdcd-4f73-8816-2508ae6c82c5)

### Data Models

[Data Models figma](https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1)
![image](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/78092728/bd36144a-b9aa-4386-bd22-34924641a952)


ID | Primary key |  
-- | -- | --
name | string | 이름
email | string | 이메일
password | string | Hashed Value
createdAt |   | 회원가입 시간
lastLoggedIn |   | 최근 로그인 시간

Plans {ID} Table [Local & Server]

ID | Primary key |  
-- | -- | --
title | string | 제목
type | int | Schedule, Todo 구분
start … |   | 시간
note | string | 메모
repeatId | int | 반복일정 묶기
categoryID | foreign key | 과제, 업무
priority | int | 중요도
isComplete | bool | 완료 여부

Chats {ID} Table [Local & Server]

ID | Primary key |  
-- | -- | --
createdAt | date format | user가 채팅 보낸 시간
content | string | user의 채팅 내용
response | string | gpt api의 답변 내용
relatedPlanId | foreign key | 관련 plan id

Category Table

ID | Primary key |  
-- | -- | --
title | string | 카테고리 이름

달력 Table [Local Only]

- 공휴일 정보
    - Material CalenderView 라이브러리 + 공공데이터포털 공휴일 api 활용

## Implementation Details

프론트엔드

- MainActivity
- CalendyApplication
    
    [Properties]
    
    `container`
    
- AppContainer
    
    [Properties]
    
    `planRepository`
    
    `todoRepository`
    

### Composables

- WeeklyCalendarPage
- MonthlyCalendarPage
    - [[Material CalenderView library](https://github.com/prolificinteractive/material-calendarview)](https://github.com/prolificinteractive/material-calendarview) + 공공데이터포털 공휴일 API 활용하여 custom calendar 구현
    - 일정 표시 및 날짜 클릭 클릭 시 해당 날짜의 plan들이 담긴 popup 표시
- TodoListPage
- EditPlanPage
- ManagerPage
- LoginPage
- SettingsPage

### ViewModels

- WeeklyCalendarViewModel
- MonthlyCalendarViewModel
- TodoListViewModel
- ManagerViewModel

### Data Layers

- PlanRepository: Expose `Plan` data to the rest of the app
    
    `getPlansStream(filter): Flow<Plan>`: retrieves plan data
    
    `insertPlan(Plan)`: insert a plan data
    
    `updatePlan(Plan)`: update a plan data
    
    `deletePlan(Plan)`: delete a plan data
    
- TodoRepository: Expose `Todo` data to the rest of the app
    
    `getTodosStream(filter): Flow<Todo>`: retrieves todo data
    
    `insertTodo(Todo)`: insert a todo data
    
    `updateTodo(Todo)`: update a todo data
    
    `deleteTodo(Todo)`: delete a todo data
    
- PlanLocalDataSource: An interface for local database through `PlanDao`
    
    `getPlansStream(filter):Flow<Plan>`: retrieves query result as stream from local database
    
    `insertPlan(Plan)`: insert a plan into local database
    
    `updatePlan(Plan)`: update a plan in local database
    
    `deletePlan(Plan)`: delete a plan in local database

### backend api

retrofit 라이브러리 활용  https://square.github.io/retrofit/


  | URI | GET | POST | PUT | DELETE
-- | -- | -- | -- | -- | --
User | /user/signup |   | create new user |   |  
User | /user/login |   | login |   |  
User | /user/logout |   | logout |   |  
User | /user/{id} | get specific user |   | edit user info |  
User | /user{id}/password |   |   | change passowrd |  
Plan | /plan |   | create a plan |   |  
Plan | /plan/{id} | view a plan specified |   | update a plan specified | delete a plan specified
Plan | /plan/sync | pull plan  data from remote DB | push plan data to remote DB |   |  
Chat | /chat/send |   | send a user’s talk to the server |   |  
Chat | /chat/history/{id} | get chat history of specific user |   |   |  

## Testing Plan

- Frontend https://developer.android.com/training/testing?hl=ko

- Backend (node)
    - unit test - jest 라이브러리 사용  https://jestjs.io/
    - integration test - supertest 라이브러리 사용  https://www.npmjs.com/package/supertest