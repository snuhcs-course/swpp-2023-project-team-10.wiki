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

**Rev. 2023/11/19 23:30 ver 1.3 (By Gunwoo Kim)**

- Updated Class Diagram
- Deleted auth features in View, Implementation Details
- Deleted auth features in Backend API
- Updated API & External Library
- Updated Testing Plan

**Rev. 2023/12/03 20:30 ver 1.4 (By Hyehyun Chu)**

- Added User Testing
- Updated Testing Plan
- Updated Class Diagram
- Updated View, Implementation Details

**Rev. 2023/12/09 00:39 ver 1.5 (By Yoonjae Jung)**

- Added Manager Implementation Details

## System Design

### System Architecture

![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/cebc4f13-b478-4e42-814e-28f51a94a6ce)

### Android Application Class Diagram

<img width="7392" alt="UILayer" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/43813975/be2ac0a8-8634-45b9-9eae-19164b6ab0cd">
<img width="11328" alt="Data Layer" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/43813975/f11bb9d3-e378-4ec3-a0df-cd7b75f69c1e">
<img width="300" alt="Manual DI" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/43813975/4f38671e-964b-4d17-95ca-7590d9886a7b">
<img width="600" alt="Datas" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/43813975/6f21e107-a6f2-40f7-8d5a-a56586ca075a">

[Figma Link](https://www.figma.com/file/kAcxIpQ4J0wVxLSyGm3ZHi/Calendy-Class-Diagrams-01-(Copy)?type=whiteboard&node-id=0%3A1&t=QxOjYCuDGEEgiTDq-1)

### Data Models

![Untitled 2](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/8f1a3c4f-8d07-40e8-bc57-87eb70e67b36)

![Untitled 3](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/b9b55cac-6109-4135-9d1e-27099cc0c437)

[https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1](https://www.figma.com/file/T92c3QIwbAr7LMgUTUQiSg/Database-Diagram-(Community)?type=design&mode=design&t=lpQzPPkn8gYLZcdf-1)

### ViewModel

<img width="3845" alt="Untitled 4" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/f833ec0f-457d-4668-8cb5-d4f90cd25014">

[https://www.figma.com/file/X6zY0h4Cxu4AysL4fiisdM/Untitled?type=whiteboard&node-id=0%3A1&t=sD3xM8wBhg73fFLQ-1](https://www.figma.com/file/X6zY0h4Cxu4AysL4fiisdM/Untitled?type=whiteboard&node-id=0%3A1&t=sD3xM8wBhg73fFLQ-1)

### View

1. Weekly Calendar page
    - View plans for the selected week
    - Navigate to neighboring weeks by swiping horizontally in the Weekly Calendar
    - Add new plan for the selected time and day by tapping the empty block of the Weekly Calendar
    - View details of a plan and navigate to Edit Plan page for the selected plan by tapping on the title of plan in the Weekly Calendar
2. Monthly Calendar page
    - View plans for the selected month
    - Days with plans that have visibility set to true will be denoted by a dot under the date number
    - View plans for a day as a pop-up by tapping on the date
    - Navigate to neighboring days by swiping horizontally in the View Day pop-up
    - Add new plan for the selected day by tapping the add button in the View Day pop-up
    - View details of a plan as a pop-up by tapping on the plan in the View Day pop-up
    - Navigate to Edit Plan page for the selected plan by tapping on the title of plan in the View Plan pop-up
3. To-Do List page
    - View all To-Do’s in chronological order
    - Filter To-Do’s by status of complete
    - View details of a To-Do and navigate to Edit Plan page for the selected plan by tapping on the title
4. Edit Plan page
    - Add/Edit/Delete plans
    - Add new plan by specifying required attributes(title, priority, start time(for schedules), end time) and optional attributes(category, memo)
    - Edit attributes(title, priority, start time, end time, category, memo) of an existing plan
    - Delete an existing plan
5. Manager page
    - Chat with AI Manager
    - Add, edit, delete, and view plans by sending a message in natural language(Korean)
    - Receive a summarized report of the plans in the desired time scope

## Implementation Details

### 1. Application Design

**Front-End Algorithms**
1. WeeklyCalendarPage
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Plan`
    - `onClickPlanButton`: Show `ViewPlanPopupVie`w for the selected `Plan`
    
    ViewPlanPopupView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Plan`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
2. MonthlyCalendarPage
    - `onClickMonthLeftButton`: View previous month
    - `onClickMonthRightButton`: View following month
    - `onClickDayButton`: Show `ViewDayPopupView` for the selected date
    
    DayPlanListView:
    
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Plan` for the selected day
    - `OnClickPlanButton`: Show `ViewPlanPopupView` for the selected `Plan`
    
    DayPlanDetailView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Plan`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
3. TodoListpage
    - `onClickAddButton`: Navigate to `EditPlanPage` to add new `Todo`
    - `onFinishCheckboxChanged`: Toggle state of selected `ToDo`
    - `onClickTodoButton`: Show `ViewTodoPopupView` for the selected `Todo`
    
    ViewTodoPopupView:
    
    - `onClickEditButton`: Navigate to `EditPlanPage` for the selected `Todo`
    - `onFinishedCheckboxChanged`: Toggle state of the selected `Todo`
4. EditPlanPage
    - `onClickDoneButton`: Appoly changes to add/edit `Plan`
    - `onClickCancelButton`: Cancel changes and go back to previous screen
    - `onClickDeleteButton`: Delete the selected `Plan`
    - `SetRepeat`: Set repetition type for the selected `Plan`
    - `DateSelector`: Set time for the selected `Plan`
    - `CategorySelector`: Set category for the selected `Plan`
        
        CategorySelectorPopupView
        
        SetRepeatPopupView
        
5. ManagerPage
    - `onClickMicButton`: Start recording voice prompt
    - `onClickSendButton`: Send the content in the message box to AI Manager

**ViewModels**

1. WeeklyCalendarViewModel
2. MonthlyCalendarViewModel
3. TodoListViewModel
4. EditPlanViewModel
5. ManagerViewModel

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
    
- TodoRepository: Expose `Todo` data to the rest of the app
    
    `getTodosStream(filter): Flow<List<Todo>>`: retrieves todo data
    
    `getYearlyTodosStream(filter): Flow<List<Todo>>`: retrieves yearly  todo data
    
    `getMonthlyTodosStream(filter): Flow<List<Todo>>`: retrieves monthly todo data
    
    `getDailyStream(filter): Flow<List<Todo>>`: retrieves daily todo data
    
    `insertTodo(Todo)`: insert a todo data
    
    `updateTodo(Todo)`: update a todo data
    
    `deleteTodo(Todo)`: delete a todo data
    
- MessageRepository: Expose `Message` data to the rest of the app
    
    `getMessagesStream(filter): Flow<List<Message>>`: retrieves Message data
    
    `insertTodo(Category)`: insert a Category data
    
    `updateTodo(Category)`: update a Category data
    
    `deleteTodo(Category)`: delete a Category data
    
- CategoryRepository: Expose `Category` data to the rest of the app
    
    `getCategoriesStream(filter): Flow<List<Category>>`: retrieves Category data
    
    `getCategoryById(id): Flow<Category>`: retrieves Category data by Id
    
    `insertTodo(Category)`: insert a Category data
    
    `updateTodo(Category)`: update a Category data
    
    `deleteTodo(Category)`: delete a Category data
    
- RepeatGroupRepository: Expose `RepeatGroup` data to the rest of the app
    
    `getRepeatGroupById(id): Flow<RepeatGroup>`: retrieves RepeatGrouup data by Id
    
    `insertTodo(RepeatGroup)`: insert a RepeatGroup data
    
    `updateTodo(RepeatGroup)`: update a RepeatGroup data
    
    `deleteTodo(RepeatGroup)`: delete a RepeatGroup data
    
- RetrofitClient: Expose local data to server using Retrofit
- CalendyAPI: define Backend API to communicate with server

### 2. Backend API

use retrofit library  [https://square.github.io/retrofit](https://square.github.io/retrofit/)

|  | URI | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| Message | /message/send |  | send a user’s talk to the server |  |  |

### 3. [Manager Implementation Details](https://github.com/snuhcs-course/swpp-2023-project-team-10/wiki/Manager-Implementation-Details)

### 4. APIs & External Libraries

**Room Library**

- Used to enable simplified local database operations

**Retrofit Library**

- Used to connect with server with java/kotlin interfaces

**OpenAI API - GPT-4**

- Used to parse text prompt given by the user into pre-trained format
- Fine-tuned to reduce increase accuracy and reduce redundancy in specifying requirements

**Google TextToSpeech API**

- Used to convert voice prompt given to AI Manager to text

**Material CalenderView Library**

- Used as basis for Monthly Calender page

**Compose Wheel Picker Library**

- Used as Time Picker basis for Edit Plan page

**Compose Rating Bar Library**

- Used as Priority Rating basis for Edit Plan page


## Testing Plan

### Frontend Testing

- Objective: To validate the unit of the software performance in frontend
- Unit Test - JUnit, Mockito
    
    Do Unit Testing for Viewmodel
    
    Get test coverage report by Jacoco
    
- Integration Test - Espresso
    
    Do Integration Testing for Data Layer
    
    Do Integration Testing for application UI
    

### Backend Testing (Node js)

- jest

### **User Testing**

- Objective: To estimate the ease of managing schedules after using the application.
- Method: 2 days of deployment study
    - SUS-based pre-survey on existing scheduling methods used
    - Use application(least 1 week of schedule should be migrated to Calendy)
    - SUS-based post-survey about Calendy
    - Compares the results of the pre-survey and post-survey
- Survey Questions
    - Usefulness of app (rated with 7 point Likert scale)
    - User satisfaction with AI Manager (rated with 7 point Likert scale)
- Goal: Overall increase in SUS-based survey and willingness to continue using