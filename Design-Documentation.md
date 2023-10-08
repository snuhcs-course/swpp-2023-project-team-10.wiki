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

User Table [Server Only]

| ID  | int  | primary key |
| --- | --- | --- |
| name | varchar(25) | user’s name |
| email | varchar(250) | user’s email |
| password | varchar(255) | hashed_value |
| created_at | timestamp | registered time |

Schedule Table [Local & Server]

| ID  | int  | primary key |
| --- | --- | --- |
| user_id | int  | foreign key |
| title | varchar(25) | title of schedule |
| start_time | timestamp | year/month/day/hour |
| end_time | timestamp | year/month/day/hour |
| memo | varchar(250) | content |
| repeat_group_id | int | group repeated schedule by group_id |
| category_id | int | foreign key |
| priority | int | priortiy of schedule |

Todo Table [Local & Server]

| ID  | int  | primary key |
| --- | --- | --- |
| user_id | int  | foriegn key |
| title | varchar(25) | title of Todo |
| start_time | timestamp | year/month/day/time/hour |
| end_time | timestamp | year/month/day/time/hour |
| memo | varchar(250) | content |
| repeat_group_id | int | group repeated Todo by group_id |
| category_id | int | foreign key |
| priority | int | priority of Todo |
| complete | bool | completion stautus |

Message Table [Local & Server]

| ID | int | Primary key |
| --- | --- | --- |
| user_id | int | foreign key |
| sent_time | timestamp | created time of message |
| message_from_manager | varchar(511) |  |
| content | varchar(511) | message content |

Category Table 

| ID | int | Primary key |
| --- | --- | --- |
| user_id | int | foreign key |
| title | varchar(25) | title of category |
| default_priority | int |  |

## Implementation Details

Frontend - jetpack compose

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
    - [Material CalenderView library](https://github.com/prolificinteractive/material-calendarview) + implement custoem calendar using public data portal public holiday API
    - Display a schedule and pop-up containing plans for that date when you click on it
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
    

### Backend API

use retrofit library  [https://square.github.io/retrofit](https://square.github.io/retrofit/)

|  | URI | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /user/signup |  | create new user |  |  |
| User | /user/login |  | login |  |  |
| User | /user/logout |  | logout |  |  |
| User | /user/{id} | get specific user |  | edit user info |  |
| User | /user{id}/password |  |  | change passowrd |  |
| Schedule/Todo | /plan |  | create a plan |  |  |
| Schedule/Todo | /plan/{id} | view a plan specified |  | update a plan specified | delete a plan specified |
| Schedule/Todo | /plan/sync | pull plan  data from remote DB | push plan data to remote DB |  |  |
| Message | /message/send |  | send a user’s talk to the server |  |  |
| Message | /message/history/{id} | get chat history of specific user |  |  |  |


## Testing Plan

- Frontend 

- Backend (node)
    - unit test - jest 라이브러리 사용  https://jestjs.io/
    - integration test - supertest 라이브러리 사용  https://www.npmjs.com/package/supertest