# Design Document(Iter 2)

진행 상태: In progress

# Software Development Principles and Practice 2023

### Product : Calendy

### Team 10 : Jajuboja (자주보자)

# Design & Documentation

**Rev. 2023/10/08 17:25 ver 1.0 (By Hochan Bang)**

- Initial creation

**Rev. 2023/10/21 00:00 ver 1.1 (By Yoonjae Jung)**

- Update Class Diagram & Data Model
- Added ViewModel Diagram
- Added View Specifications
- Added Front-End Algorithms
- Removed redundant data model specification
- Added API & external library usage details

## System Design

### System Architecture

![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/54761229/d1d502bd-8ace-44f4-9a67-8e43fa91506a)

### Android Application Class Diagram

<img width="14100" alt="Calendy_Class_Diagrams_01_(Copy)" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/54761229/72d61fd9-7fbd-4d57-89d0-6b1c0f34f2cc">

[https://www.figma.com/file/rOKzNxNPedRaR2C9YD7tlc/Class-Diagram-Template-(Community)?type=whiteboard&node-id=1%3A47&t=SvrxN9rCZYornm9u-1](https://www.figma.com/file/kAcxIpQ4J0wVxLSyGm3ZHi/Calendy-Class-Diagrams-01-(Copy)?type=whiteboard&node-id=0%3A1&t=QxOjYCuDGEEgiTDq-1)

### Data Models

![Slice_1](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/54761229/cf7fee17-d6a3-4d78-9a64-e39bcba793c4)

[https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1](https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1)

### ViewModel

<img width="3845" alt="Untitled 1" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/54761229/e191946d-1aa0-4d0c-86f4-8d82dc7e635a">

[https://www.figma.com/file/X6zY0h4Cxu4AysL4fiisdM/Untitled?type=whiteboard&node-id=0%3A1&t=sD3xM8wBhg73fFLQ-1](https://www.figma.com/file/X6zY0h4Cxu4AysL4fiisdM/Untitled?type=whiteboard&node-id=0%3A1&t=sD3xM8wBhg73fFLQ-1)

### View

1. Login page
    - Login using email and password
2. Weekly Calendar page
    - View plans for the selected week
    - Add new plan
    - View details of a plan as a pop-up by tapping on the title
    - Navigate to Edit Plan page for the selected plan by tapping on the edit button in the View Plan pop-up
3. Monthly Calendar page
    - View plans for the selected month
    - Days with plans that have visibility set to true will be denoted by a dot under the date number
    - View plans for a day as a pop-up by tapping on the date
    - Navigate to neighboring days by swiping horizantally in the View Day pop-up
    - Add new plan for the selected day by tapping the add button in the View Day pop-up
    - View details of a plan as a pop-up by tapping on the plan in the View Day pop-up
    - Navigate to Edit Plan page for the selected plan by tapping on the edit button in the View Plan pop-up
4. To-Do List page
    - View all To-Do’s in chronological order
    - Filter To-Do’s by time, priority, category, and state
    - View details of a To-Do as a pop-up by tapping on the title
    - Navigate to Edit Plan page for the selected plan by tapping on the edit button in the View To-Do pop-up
5. Edit Plan page
    - Add/Edit/Delete plans
    - Add new plan by specifying required attributes(title, priority, start time(for schedules), end time, repetition, visibility) and optional attributes(category, memo)
    - Edit attributes(title, priority, start time, end time, repetition, category, memo, visibility) of an existing plan
    - Delete an existing plan
6. Manager page
    - Chat with AI Manager
    - Add, edit, delete, and view plans by sending a message in natural language(Korean)
    - Receive a summarized report of the plans in the desired time scope

## Implementation Details

### 1. Application Design

**Front-End Algorithms**

1. LoginPage
    - `onClickLoginButton`: Attept login using the input email and password
    - `onClickSignupButton`: Navigate to `SignUpUage`
    - `onClickChangePasswordButton`: Navigate to `ChangePasswordPage`
2. WeeklyCalendarPage
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Plan`
    - `onClickPlanButton`: Show `ViewPlanPopupVie`w for the selected `Plan`
    
    ViewPlanPopupView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Plan`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
3. MonthlyCalendarPage
    - `onClickMonthLeftButton`: View previous month
    - `onClickMonthRightButton`: View following month
    - `onClickDayButton`: Show `ViewDayPopupView` for the selected date
    
    ViewDayPopupView:
    
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Plan` for the selected day
    - `OnClickPlanButton`: Show `ViewPlanPopupView` for the selected `Plan`
    
    ViewPlanPopupView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Plan`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
4. TodoListpage
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Todo`
    - `onFinishCheckboxChanged`: Toggle state of selected `ToDo`
    - `onClickTodoButton`: Show `ViewTodoPopupView` for the selected `Todo`
    
    ViewTodoPopupView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Todo`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
5. EditPlanPage
    - `onClickCancelButton`: Cancel changes and go back to previous screen
    - `onClickDeleteButton`: Delete the selected `Plan`
    - `onClickRepeatButton`: Set repetition type for the selected `Plan`
    - `onClickStartTimeButton`: Set start time for the selected `Plan`
    - `onClickEndTimeButton`: Set end time for the selected `Schedule`
    - `onClickMemoButton`: Set content of memo for the selected `Plan`
    - `onFinishCheckboxChanged`: Toggle state of the selected `Todo`
6. ManagerPage
    - `onClickMicButton`: Start recording voice prompt
    - `onClickSendButton`: Send the content in the message box to AI Manager

**ViewModels**

1. LoginViewModel
2. WeeklyCalendarViewModel
3. MonthlyCalendarViewModel
4. TodoListViewModel
5. EditPlanViewModel
6. ManagerViewModel

**Data Layers**

- ScheduleRepository: Expose Schedule data to the rest of the app
    
    `getPlansStream(filter): Flow<Plan>`: retrieves plan data
    
    `insertPlan(Plan)`: insert a plan data
    
    `updatePlan(Plan)`: update a plan data
    
    `deletePlan(Plan)`: delete a plan data
    
- TodoRepository: Expose `Todo` data to the rest of the app
    
    `getTodosStream(filter): Flow<Todo>`: retrieves todo data
    
    `insertTodo(Todo)`: insert a todo data
    
    `updateTodo(Todo)`: update a todo data
    
    `deleteTodo(Todo)`: delete a todo data
    
- ScheduleLocalDataSource: An interface for local database through `ScheduleDao`
    
    `getSchedulesStream(filter):Flow<Plan>`: retrieves query result as stream from local database
    
    `insertSchedule(Schedule)`: insert a `Schedule` into local database
    
    `updateSchedule(Schedule)`: update a `Schedule` in local database
    
    `deleteSchedule(Schedule)`: delete a `Schedule` in local database
    
- TodoLocalDataSource: An interface for local database through `TodoDao`
    
    `getTodosStream(filter):Flow<Plan>`: retrieves query result as stream from local database
    
    `insertTodo(Todo)`: insert a `Todo` into local database
    
    `updateTodo(Todo)`: update a `Todo` in local database
    
    `deleteTodo(Todo)`: delete a `Todo` in local database
    

### 2. Backend API

use retrofit library  [https://square.github.io/retrofit](https://square.github.io/retrofit/)

|  | URI | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /user/signup |  | create new user |  |  |
| User | /user/login |  | login |  |  |
| User | /user/logout |  | logout |  |  |
| User | /user/{id} | get specific user |  | edit user info |  |
| User | /user{id}/password |  |  | change password |  |
| Schedule/Todo | /plan |  | create a plan |  |  |
| Schedule/Todo | /plan/{id} | view a plan specified |  | update a plan specified | delete a plan specified |
| Schedule/Todo | /plan/sync | pull plan  data from remote DB | push plan data to remote DB |  |  |
| Message | /message/send |  | send a user’s talk to the server |  |  |
| Message | /message/history/{id} | get chat history of specific user |  |  |  |

### 3. APIs & External Libraries

**OpenAI API - GPT-4**

- Used to parse text prompt given by the user into pre-trained format
- Fine-tuned to reduce increase accuracy and reduce redundancy in specifying requirements

**Google TextToSpeech API**

- Used to convert voice prompt given to AI Manager to text

**Material CalenderView Library**

- Used as basis for Monthly Calender page

## Testing Plan

- Unit Test - JUnit, Mockito
- Integration Test - Espresso