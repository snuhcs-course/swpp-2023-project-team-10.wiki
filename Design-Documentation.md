# Software Development Principles and Practice 2023

### Product : Calendy

### Team 10 : Jajuboja (자주보자)

# Design & Documentation

**Rev. 2023/10/08 17:25 ver 1.0 (By Hochan Bang)**

- Initial creation

**Rev. 2023/10/21 00:00 ver 1.1 (By Yoonjae Jung)**

- Updated Class Diagram & Data Model
- Added ViewModel Diagram
- Added View Specifications
- Added Front-End Algorithms
- Removed redundant data model specification
- Added API & external library usage details

**Rev. 2023/11/05 18:00 ver 1.2 (By Jaemin Choi)**

- Updated Class Diagram & Data Model
- Updated Testing plan
- Updated Application design

## System Design

### System Architecture

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%20fee364d52a0a4919923ad079e5dd3ce5/Untitled.png)

### Android Application Class Diagram

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%20fee364d52a0a4919923ad079e5dd3ce5/Untitled%201.png)

[https://www.figma.com/file/rOKzNxNPedRaR2C9YD7tlc/Class-Diagram-Template-(Community)?type*=whiteboard&node-id=1%3A47&t=SvrxN9rCZYo*rnm9u-1](https://www.figma.com/file/kAcxIpQ4J0wVxLSyGm3ZHi/Calendy-Class-Diagrams-01-(Copy)?type=whiteboard&node-id=0%3A1&t=QxOjYCuDGEEgiTDq-1)

### Data Models

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%20fee364d52a0a4919923ad079e5dd3ce5/Untitled%202.png)

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%20fee364d52a0a4919923ad079e5dd3ce5/Untitled%203.png)

[https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1](https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1)

### ViewModel

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%20fee364d52a0a4919923ad079e5dd3ce5/Untitled%204.png)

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
    
    DayPlanListView:
    
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Plan` for the selected day
    - `OnClickPlanButton`: Show `ViewPlanPopupView` for the selected `Plan`
    
    DayPlanDetailView:
    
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
    - `onClickDoneButton`: Appoly changes to add/edit `Plan`
    - `onClickCancelButton`: Cancel changes and go back to previous screen
    - `onClickDeleteButton`: Delete the selected `Plan`
    - `SetRepeat`: Set repetition type for the selected `Plan`
    - `DateSelector`: Set time for the selected `Plan`
    - `CategorySelector`: Set category for the selected `Plan`
        
        CategorySelectorPopupView
        
        SetRepeatPopupView
        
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

- PlanRepository: Expose `Plan` data to the rest of the app that integrate `Schedule` and `Todo`
    
    `getPlansStream(filter): Flow<List<Plan>>`: retrieves plan data
    
    `getPlanById(id): Flow<Plan>`: retrieves Plan data by Id
    
    `getAllPlans(): Flow<List<Plan>>`: retrieves whole plan data
    
- ScheduleRepository: Expose `Schedule` data to the rest of the app
    
    `getSchedulesStream(filter): Flow<List<Schdule>>`: retrieves schedule data
    
    `insertPlan(Plan)`: insert a schedule data
    
    `updatePlan(Plan)`: update a schedule data
    
    `deletePlan(Plan)`: delete a schedule data
    
- ScheduleLocalDataSource: An interface for local database through `ScheduleDao`
- TodoRepository: Expose `Todo` data to the rest of the app
    
    `getTodosStream(filter): Flow<List<Todo>>`: retrieves todo data
    
    `getYearlyTodosStream(filter): Flow<List<Todo>>`: retrieves yearly  todo data
    
    `getMonthlyTodosStream(filter): Flow<List<Todo>>`: retrieves monthly todo data
    
    `getDailyStream(filter): Flow<List<Todo>>`: retrieves daily todo data
    
    `insertTodo(Todo)`: insert a todo data
    
    `updateTodo(Todo)`: update a todo data
    
    `deleteTodo(Todo)`: delete a todo data
    
- TodoLocalDataSource: An interface for local database through `TodoDao`
- MessageRepository: Expose `Message` data to the rest of the app
    
    `getMessagesStream(filter): Flow<List<Message>>`: retrieves Message data
    
    `insertTodo(Category)`: insert a Category data
    
    `updateTodo(Category)`: update a Category data
    
    `deleteTodo(Category)`: delete a Category data
    
- MessageLocalDataSource: An interface for local database through `MessageDao`
- CategoryRepository: Expose `Category` data to the rest of the app
    
    `getCategoriesStream(filter): Flow<List<Category>>`: retrieves Category data
    
    `getCategoryById(id): Flow<Category>`: retrieves Category data by Id
    
    `insertTodo(Category)`: insert a Category data
    
    `updateTodo(Category)`: update a Category data
    
    `deleteTodo(Category)`: delete a Category data
    
- CategoryLocalDataSource: An interface for local database through `CategoryDao`
- RepeatGroupRepository: Expose `RepeatGroup` data to the rest of the app
    
    `getRepeatGroupById(id): Flow<RepeatGroup>`: retrieves RepeatGrouup data by Id
    
    `insertTodo(RepeatGroup)`: insert a RepeatGroup data
    
    `updateTodo(RepeatGroup)`: update a RepeatGroup data
    
    `deleteTodo(RepeatGroup)`: delete a RepeatGroup data
    
- RepeatGroupLocalDataSource: An interface for local database through `RepeatGroupDao`
- RetrofitClient: Expose local data to server using Retrofit
- CalendyAPI: define Backend API to communicate with server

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

### Frontend Testing

- Unit Test - JUnit, Mockito
    
    Do Unit Testing for Viewmodel and Data layer
    
    Get test coverage report by Jacoco
    
- Integration Test - Espresso
    
    Do Integration Testing for application UI
    

### Backend Testing (Node js)

- jest