# Software Development Principles and Practice 2023

### Product : Calendy

### Team 10 : Jajuboja (자주보자)

# Requirement & Specification Guidelines

**Rev. 2023/10/05 10:25 ver 1.0 (By Hochan Bang)**

- Initial creation

**Rev. 2023/10/21 00:00 ver 1.1 (By Yoonjae Jung)**

- Separated Use Cases & User Stories and added User Stories

**Rev. 2023/11/5 10:00 ver 1.2 (By Jaemin Choi)**

- Add detail wireframe of AI manager feature & update competitive landscape

**Rev. 2023/11/12 23:50 ver 1.3 (By Gunwoo Kim)**

- Update User Stories for User Acceptance Test


# Abstact

In today's busy world, keeping track of your schedule is a necessity. Whether it's classes, work, assignments, to-dos, or appointments with people, we use a variety of different methods and tools to keep track of our schedules, including calendars, weekly schedules, and to-do lists. Sometimes, however, our schedules can get scattered and confusing, and we can miss important things.

Calendy is a scheduling software developed to solve this problem, giving users the ability to effectively manage and organize their schedules. It offers a variety of forms for managing your schedule, and you can see them all at a glance on one screen.

Furthermore, Calendy provides a personalized schedule management service based on your schedule information. Before you start your day, Calendy provides you with a briefing that includes your schedule for the day, as well as reminders of important events in the near future, and helps you manage your schedule in the form of a conversation with an AI manager.

# Customer

- People who struggle to manage multiple schedules in their private and public lives.
- People who feel fatigued and confused by disparate scheduling tools
- People who often forgetting and missing things that need to be done

# Competitive Landscape

![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/368f828b-88dc-4bb7-8038-e2e4f913c64f)

# Terms

**Plan :** A collective term for plans and to-do lists.

************************Schedule :************************ Plan with start and end time. 

**Todo :** Plan with only one time information(deadline).

# Functional Requirements

## Use Cases

### Case 01 : Sign Up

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
        2. Write other optional contents (repeating, category, priority)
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

## User Stories

### User Story 1: Integrated Management of To-Do’s and Schedules

- As an organized person, I want to manage my tasks, personal schedules, and official schedules(such as school and work) in one application, so that I don’t have to use multiple services to manage my duties.
- Acceptance Criteria:
  - Given I am on the Weekly / Monthly Calendar page, then all the plans for that week / month should be distinguishably visible.
  - Given I am on the Todo List Page, When I set the filter or leave it as none, Then all the ToDo’s matching the condition should be visible, including the ones that weren’t visible in the Weekly Calendar Page and Monthly Calendar page due to not having a specified deadline.

### User Story 2: Insert Plan via Text Prompt

- As a user, I want to add new plan quickly using a simple text prompt, so that I can easily update my schedule without navigating through complex menus.
- Acceptance Criteria:
  - Given I am on the Manager Page, When I send a message such as “이번 주 목요일에 컴퓨터구조 시험 추가해줘.”, Then AI Manager should insert corresponding plan (in this case, “컴퓨터구조 시험” for this Thursday) and notice me.

### User Story 3: Delete Plans via Text Prompt

- As a user, I want to delete all my plans for today with a single text prompt, so that I don’t have to go through the pain of deleting all the plans one-by-one.
- Acceptance Criteria:
  - Given I am on the Manager Page, When I send a message such as “오늘 계획 모두 삭제해줘.”, Then AI Manager should delete all the plans of today and notice me.

### User Story 4: Get Summarized Report of Plans

- As a user, I want to receive text summaries for a specific time scope of my future in natural language, so that I can intuitively & quickly evaluate the plans of my upcoming days.
- Acceptance Criteria:
  - Given I am on the Manager Page, When I ask AI Manager for the summarization of my plans up to a certain point in time, Then AI Manager should give a summarized report that reflects priority & number of plans in natural language.

### User Story 5: Manage Plans via Voice Prompt

- As a user who don’t have free hand now, I want to use AI Manager feature with a single voice command, so that I don’t have to go through finding the correct time scope and typing in all the details.
- Acceptance Criteria:
  - Given I am on the Manager Page, When I click the Mic Button, Then AI Manager should recognize correct voice prompt as text and execute the requested task.
  - Given I am using Bixby assistant, When I speak natural language commands for Calendy, Then Calendy app should be open displaying AI Manager page and AI Manager should handle my prompt.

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

- Calendy overall wireframe

<img width="846" alt="Untitled 1" src="https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/d2119bf9-0825-4ef9-8654-52bc2eb05c81">

- AI manager detail wireframe

![Untitled 2](https://github.com/snuhcs-course/swpp-2023-project-team-10/assets/68260005/6e7b47e9-997c-42e3-8b3f-1dadfcef5042)