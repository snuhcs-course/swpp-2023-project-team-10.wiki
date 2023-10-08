# Software Development Principles and Practice 2023

### Product : Calendy

### Team 10 : Jajuboja (자주보자)

# Requrement & Specification Guidelines

**Rev. 2023/10/05 10:25 ver 1.0 (By Hochan Bang)**

- Initial creation

# Abstact

In today's busy world, keeping track of your schedule is a necessity. Whether it's classes, work, assignments, to-dos, or appointments with people, we use a variety of different methods and tools to keep track of our schedules, including calendars, weekly schedules, and to-do lists. Sometimes, however, our schedules can get scattered and confusing, and we can miss important things.

Calendy is a scheduling software developed to solve this problem, giving users the ability to effectively manage and organize their schedules. It offers a variety of forms for managing your schedule, and you can see them all at a glance on one screen.

Furthermore, Calendy provides a personalized schedule management service based on your schedule information. Before you start your day, Calendy provides you with a briefing that includes your schedule for the day, as well as reminders of important events in the near future, and helps you manage your schedule in the form of a conversation with an AI manager.

# Customer

- People who struggle to manage multiple schedules in their private and public lives.
- People who feel fatigued and confused by disparate scheduling tools
- People who often forgetting and missing things that need to be done

# Competitive Landscape


  | Schedule | Todo | Briefing | Text-based feautre call
-- | -- | -- | -- | --
Google Calendar | o | o | x | x
Samsung Calendar | o | x | x | x
Todo mate | x | o | x | x

# Terms

**Plan :** A collective term for plans and to-do lists.

************************Schedule :************************ Plan with start and end time. 

**Todo :** Plan with only one time information(deadline).

# Functional Requirements

## User Stories & Use Cases

### Case 01 : Sign Up

- ********User Story :********
    - As a user, I want to sign up to service with my email as id, so that I get my own account and save my plan data to server and get authentication to use AI Manager service
- **Goal**: User wants to create own account
- **Actor**: User
- **Pre-conditions**: User is at the sign up page. User’s device is connected to internet.
- **Main Scenario:**
    1. User enters sign up page.
    2. User enters own email and password, confirm password.
    3. App sends sign up request to server.
    4. Server sends verification code to user’s email.
    5. User gets code and enter it into input view.
    6. App sends code to server, and server creates new account 
- **Success End**: User gets account with his/her email.
- **Failure End & Extensions**:
    1. Internet connection failure
        1. App alerts network connection error (”인터넷 접속이 원활하지 않습니다”)
        2. User checks internet connection and retries.
    2. Invalid password (confirm password not corresponding, or password requirements not fulfilled)
        1. Alert user to check the password or confirm password.
        2. User re-enters password or confirm password.
    3. Email already exists
        1. Server responses fail. 
        2. App alerts the email already exists (”이미 가입된 이메일입니다.”)
        3. User re-enters with other email.

### Case 02 : Sign In

- ********************User Story:********************
    - As a user, I want to get sign in with my existing account, so that I can get my existing data from server, get authorization to use AI Manager, and save my plan data to server.
- **Goal:** User wants to log in with his/her own account
- **Actor**: User
- **Pre-conditions**: System have no cached account info. User’s device is connected to internet.
- **Main Scenario**:
    1. User enters email and password
    2. App requires verification to server, and gets response
    3. Logged in account data is cached into local storage
    4. App requests existing user data from server, and save them to local storage if exists
- **Success End**: User account and user data is cached into local storage
- **Failure End & Extensions**:
    1. Internet connection failure
        1. App alerts network connection error (”인터넷 접속이 원활하지 않습니다”)
        2. User checks internet connection and retries.
    2. Incorrect Password or Invalid Account (email not exists)
        1. App alerts that no email account exists or password is invalid (”이메일 혹은 비밀번호가 올바르지 않습니다.”)
        2. User re-enters account information

### Case 03 : View Weekly Schedule

- ********************User Story:********************
    - As a user, I want to get a page with my whole plans of this week, so that I can check or edit my plans of this week.
- **Goal:** User gets a screen with all the plans of the week
- **Actor**: User
- **Pre-conditions**: User is at weekly view page
- **Main Scenario**:
    1. User moves to weekly view page
    2. From the local storage, bring plan datas of the week
    3. Fill weekly view with the data. 
- **Success End**: User gets view with weekly plans
- **Failure End & Extensions**:
    
    

### Case 04 : View Monthly Schedule

- ********************User Story:********************
    - As a user, I want to get a page with my whole plans of this month, so that I can check or edit my plans of this month.
- **Goal:** User gets a screen with all the plans of the Month
- **Actor**: User
- **Pre-conditions**: User is at monthly view page
- **Main Scenario**:
    1. User moves into monthly view page
    2. From the local storage, bring plan datas of the month
    3. Fill monthly view with the data. 
- **Success End**: User gets view with monthly plans
- **Failure End & Extensions**:

### Case 05 : View Daily Plan from Monthly Page

- ********************User Story:********************
    - As a user, I want to select a single plan from monthly view, so that I can show detail of the plan and edit it.
- **Goal:** Open detailed page of selected single plan.
- **Actor**: User
- **Pre-conditions**: User is at monthly page, and selects a day with at least one plan.
- **Main Scenario**:
    1. User selects a day with at least one plan.
    2. Pop up which contains list of plans of the selected day.
    3. User select one of them.
    4. Move to Single view.
- **Success End**: User moved to single plan which has selected.
- **Failure End & Extensions**:
    1. User clicks day with no plan.
        1. The day is selected, but no pop up opens.
        2. If selected again, move to add plan (=edit plan) view.

### Case 06 : View Daily Plan from Weekly Page

- ********************User Story:********************
    - As a user, I want to select a single plan from weekly view, so that I can show detail of the plan and edit it.
- **Goal:** Open detailed page of selected single plan.
- **Actor**: User
- **Pre-conditions**: User is at weekly page, and selects a time slot with at least one plan.
- **Main Scenario**:
    1. User selects a time slot with at least one plan.
    2. Pop up which contains list of plans of the selected time.
    3. User select one of them.
    4. Move to Single view.
- **Success End**: User moved to single plan which has selected.
- **Failure End & Extensions**:
    1. User clicks time with no plan.
        1. Do nothing.

### Case 07 : View Todo List

- ********************User Story:********************
    - As a user, I want to get a page with my whole todo lists, so that I can check or edit, toggle done.
- **Goal:** User gets list of todo list within some days
- **Actor**: User
- **Pre-conditions**: User is at Todo list page
- **Main Scenario**:
    1. User moves into todo list page
    2. From the local storage, bring todo datas within 7 days, starting from today
    3. Fill todo element in the list, in sorted order
    4. If user scrolls up at the top, bring former todo datas within 7 days
    5. If user scrolls down at the bottom, bring latter todo datas within 7 days
- **Success End**: User can see todo list of periods.
- **Failure End & Extensions**:
    1. If user scrolls up or down but no data to load 
        1. Do nothing. Keep the todo view components unchanged

### Case 08 : Add Plan

- ********************User Story:********************
    - As a user, I want to get adding plan page, so that I can add a schedule or todo.
- **Goal:** User wants to add plan
- **Actor**: User
- **Pre-conditions**: User can click ‘Add Plan’ button. It’s in weekly/monthly page, daily popup, todo list page, and monthly todo list view.
- **Main Scenario**:
    1. User clicks ‘Add plan’ button.
    2. Opens plan Editing page. System automatically write default time values.
    3. Writes content of plan. 
        1. At least title and time is required.
            1. If it is a schedule, enter start and end time or day.
            2. If it is a todo, enter only a single time or day or month or year.
        2. Write other optional contents (repeating, location, memo, color)
    4. Press done button.
- **Success End**: Data is saved in local storage, and it will be displayed in each views.
- **Failure End & Extensions**:
    1. User did not enter the title.
        1. Save title as (”제목 없음”)
    2. User tireds to get out from page
        1. Ask user to save or abandon the contents (”작성중인 계획을 저장하시겠습니까? / 저장하기 / 삭제하기”)
        2. If user selected save, save the plan and leave page
        3. If user selected delete, abandon the contents and leave page
    3. App or page is closed unexpectedly
        1. Contents are lost and the data will not be saved.
    

### Case 09 : Edit Plan

- ********************User Story:********************
    - As a user, I want to get editing page of selected plan, so that I can edit detail of a selected schedule or todo.
- **Goal:** User wants to edit selected plan
- **Actor**: User
- **Pre-conditions**: User can click ‘Edit Plan’ button. It’s in single plan view at daily popup, todo list page, and monthly todo list view.
- **Main Scenario**:
    1. User clicks ‘Edit plan’ button.
    2. Opens plan Editing page. System finds the corresponding plan data in local storage and set the values.
    3. Edit content of plan. 
    4. Press done button.
- **Success End**: Data is edited , and it will be displayed in each views.
- **Failure End & Extensions**:
    1. User did not enter the title.
        1. Save title as (”제목 없음”)
    2. User tireds to get out from page
        1. Ask user to save or abandon the contents (”변경 사항을 저장하시겠습니까? / 저장하기 / 삭제하기”)
        2. If user selected save, update the plan and leave page.
        3. If user selected delete, abandon the edited contents and leave page.
    3. App or page is closed unexpectedly
        1. Edited contents are lost and the data will not be updated.
        

### Case 10 : AI Manager - Get Daily Briefing

- ********************User Story:********************
    - As a user, I want to get briefing of today, so that I can know my today’s schedule and works to do, and also remind up the works within few days.
- **Goal:** User gets daily briefing
- **Actor**: User wants to get daily briefing at morning (8 am)
- **Pre-conditions**: User’s device is connected to internet. App is running in background.
- **Main Scenario**:
    1. App requires server to make briefing with the plan data within 3 days starting from today.
    2. Server sends API call, get response, and send back to app.
    3. App gets response.
    4. App send push alarm and add the text to chat page.
- **Success End**: User gets daily briefing with today’s plans and reminders of important plans within few days
- **Failure End & Extensions**:
    1. User’s device is not connected to internet
        1. Alert user to check internet connection (”인터넷 연결을 확인해주세요”)
    

### Case 11 : AI Manager - Add or Edit Plan by Text

- ********************User Story:********************
    - As a user, I want to add or edit plan by text, so that I can write natural language to make and edit plans.
- **Goal:** User wants to add or edit existing plan by natural language text
- **Actor**: User
- **Pre-conditions**: User is at AI Manager chat page. User’s device is connected to internet.
- **Main Scenario**:
    1. User wirtes text into textview, and press send.
    2. App sends request with the text to server.
    3. Server requests text interpretion to AI API.
    4. Server gets formatted data from AI API, and send response to app
    5. App gets response, post-process the data, add new plan or edit existing plan
- **Success End**: Plan is successfully added or edited.
- **Failure End & Extensions**:
    1. Failed internet connection
        1. Alert user to check the network.
        2. User checks internet, and retries
    

### Case 12 : AI Manager - Reminder and Recommendation

- ********************User Story:********************
    - As a user, I want to get reminder or recommendation to do at empty time, so that I can aviod missing important task or can do my work when I’m not busy.
- **Goal:** User wants to get reminder or recommendation for work in empty time
- **Actor**: User
- **Pre-conditions**: User’s device is connected to internet. App is running in background.
- **Main Scenario**:
    1. If there is no plan on the time, find some todo that is important and undone within 3 days
    2. It sends push message to user, which includes reminder and recommendation to do the undone work.
    3. Message will also be saved in the chat log.
- **Success End**: User gets push message.
- **Failure End & Extensions**:
1. User’s device is not connected to internet
    1. Alert user to check internet connection (”인터넷 연결을 확인해주세요”)

### Case 13 : Backup schedule data

- ********************User Story:********************
    - As a user, I want my local plan data get backed up to server, so that I can preserve my data even if I lost access to my local app (in case of device lost or app reset etc.).
- **Goal:** User wants to save data to server
- **Actor**: User
- **Pre-conditions**: User has logged in. User’s device is connected to internet.
- **Main Scenario**:
    1. App sends local data to server.
    2. 
- **Success End**: User gets push message.
- **Failure End & Extensions**:
1. User’s device is not connected to internet
    1. Alert user to check internet connection (”인터넷 연결을 확인해주세요”)

# Non-functional Requirements

## Performance

### AI API Call

- Total API Call should be at most 3 call
- Total response time from user request should not be late more than 2 seconds, for every AI prompt request

### CRUD API Call

- For local storage, performance time from calling (searching) existing data to showing data as view should not be late more than 0.5 seconds, for every screen

### UI element optimization

- For each view with a lot of plan list, they should not be laggy

## Usablility

### AI Manager usability

- for a single prompt request about a plan, app should find exact plan data

# User Interface Requirements
![image](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/78092728/42ab520d-3655-401b-bd99-05d4788036fd)
