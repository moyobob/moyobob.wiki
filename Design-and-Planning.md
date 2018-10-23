# Moyobob

Design and Planning Document

2018/10/22,
Version 1.0

## Revision

- 1.0 2018-10-22 - initial document :tada:

## System Architecture

### Deployment Architecture

![Deployment Architecture](deployment-architecture.png)

- Docker and docker-compose for deploying
  - Easy to deploy
- [Bjoern](https://github.com/jonashaag/bjoern) for WSGI
  - Zero configuration
  - Small and fast
- [Caddy](https://caddyserver.com/) for Web Server
  - Easy configuration
  - Automatic HTTPS

### Backend Architecture

![Backend Architecture](backend-architecture.png)

- Websocket with [Django Channels](https://channels.readthedocs.io/en/latest/)
- Cache with [Redis](https://redis.io/)

We decided to show information like party status, which needs to interact and be notified to users as they change the information, using Websocket and Cache.

### Frontend Architecture

![Frontend Architecture](frontend-architecture.png)

- Websocket with rxjs
- Angular's Service-Component system

## Design Detail

## Frontend Design Detail

![View Design](view-design.png)

[View Design](View-Design.md)


[Common]: #Common
[Top Bar]: #Top-Bar-Component
[Side Bar]: #Side-Bar-Component
[Lobby]: #Lobby
[Create Party]: #Create-Party
[Party]: #Party
[Selecting Restaurant]: #Selecting-Restaruant-Component
[Selecting Menu]: #Selecting-Menu-Component
[Ordering]: #Ordering-Component
[Ordered]: #Ordered-Component
[Payment]: #Payment-Component
[End]: #End
[User Info]: #User-Info
[Restaurant List]: #Restaurant-List
[Restaurant]: #Restaurant
[Menu List]: #Menu-List
[Payment List]: #Payment-List

## Components

### Common

This will be shown in every page.

- Top Bar Component
- Side Bar Component

#### Top Bar Component

Vertical Scrolling should hide this component in mobile landscape.
- Logo : `<img>`
- Side Bar Button : `<button>`; when pressed, shows the [Side Bar].
- My Info Button : `<button>`; when pressed, moves to [User Info].

#### Side Bar Component

Shown when pressing Side Bar Button in [Top Bar] Component.

*삭제됨* Group List Button : `<button>`; when pressed, moves to [Group List].

*삭제됨* Restaurant List Button : `<button>`; when pressed, moves to [Restaurant List].

- Payment List Button : `<button>`; when pressed, moves to [Payment List].

### Lobby (`/party`)

The Main Page.

*삭제됨* 공개 팟이나 내가 속한 그룹의 팟만 팟 목록에 표시된다. 

- Party List : `<ul>`; Shows the party already joined at top. Clicking on a [Party] in the list moves to corresponding [Party].
  - Party Info : `<div>`
    - Party Name : `<span>`
    - Group Name : `<span>`
    - Number of Participants : `<span>`
    - Current State : `<span>`
    - etc ([Specification](Specification.md#팟))
  - Make Party Button : `<button>`; when pressed, moves to [Create Party].

#### Create Party (`/party/create`)

Can create [Party].

*삭제됨* 팟을 생성하기 위해 필요한 정보들을 받는 input으로 이루어진다.

- Party Name : `<input>`
- Party Characteristic : `<select>`
  - Public : `<option>`
  - Protected : `<option>`
  - Private : `<option>`
- Group Name : `<input>`; should hide when [Party] is public
- Place to Eat : `<input>`
- Restaurant : `<input>`; Optional, [Party] starts with status [Selecting Menu] when provided
- etc ([Specification](Specification.md#팟))
- Submit Button : `<button>`; when pressed, creates a [Party], and moves to [the page of that Party](#Party).

### Party (`/party/:id`)

Provides the main features such as choosing menus. Different infos are shown with respect to participation status and party status.

- Shows regardless of participation status
  - Party Name : `<h2>`
  - Group Name : `<h3>`
  - Number of Participants : `<span>`
  - Restaurant Chosen: `<span>`; if not chosen, blank
  - etc
  - Lobby Button : `<button>`; pressing this button won't leave the party
  - Leave Button : `<button>`
    - when pressed before the party is in `Select Menu` status, clear any information related to user;
    - when pressed after the party is in `Ordered`, leave the party with the history of party and payment information, and the payment information can be shown in [Payment List] Page.
- Not Participating
  - Clicking the Party in the Lobby changes the participation status to Participating
- Participating: when participating, shows the corresponding component.
  - [Selecting Restaurant]
  - [Selecting Menu]
  - [Ordering]
  - [Ordered]
  - [Payment]
  - [End]

#### Selecting Restaurant Component

- Search Restaurant : `<input>`; search with restaurant name and/or restaurant category.
  - Search Button : `<button>`; when pressed, moves to [Restaurant List]
- List of Selected Restaurant : `<ul>`; most voted top
  - Pressing the restaurant votes for that restaurant.
  - Proceed Button : `<button>`; shown only to Party Leader, when pressed, restaurant selection is complete and moves to [Selecting Menu]

#### Selecting Menu Component

- User List : `<table>`; Users and their menus are shown, and mine should be the top. Pressing my list moves to [Menu List].
  - User Name : `<span>`
  - Menu : `<div>`; if no menus are chosen, shows the ? icon
  - Proceed Button : `<button>`; When every user presses the Proceed Button then the party status changes to [Ordering]

#### Ordering Component
 
*삭제됨* 선택된 메뉴들의 합산

- Payment Info : `<ul>`
  - Users' name and price are shown for each menu (`<li>`)
- Phone number for restaurant : `<span>`
- Ordered Button : `<button>`; shown only to Party Leader, when pressed, moves to [Ordered]

#### Ordered Component

- A message is shown to notify that the order is complete.
- Expected Time : `<span>`; Party Leader can put this. If not put, not shown.
- Payment Complete : `<button>`; shown only to Party Leader, when pressed, User List is shown, and selecting who paid for the meal moves to [Payment].

#### Payment Component
    
Shows the required amount of money to pay.

- how much one should pay : `<h2>`
- the person who paid for the meal : `<h3>`
- the means to pay the bill : `<span>`
  - Account Number etc; retrieved from user info or can register when the case is the user registered only for this party.
- menu one picked and the price : `<ul>`

*삭제됨* 모든 유저가 나가기 버튼을 눌러 나가면 `종료` 상태로 이동
*삭제됨* 모든 수금이 resolve될 때 까지 팟의 정보는 보존된다.

### Menu List

Every user can select his or her menu.

- List of chosen menu : `<ul>`
  - Pressing menu assigns oneself to the menu.
- Add Menu Button : `<button>`
  - when pressed, shows the list of all menus of the restaurant.
  - Selecting one or more menus, selecting assignees (can be none) and pressing Add Button adds the menu with corresponding information.

### User Info (`/user/:username`)

Shows or modifies user information.

- Name : `<span>`
- E-mail : `<span>`
- Contact Info : `<span>`
- Payment Info : `<span>`
- Modify Button : `<button>`

### Restaurant List Component

List all restaurants or search for the specific restaurant.

- Search Bar : `<input>`
- Search Button : `<button>`
- List of Restaurants : `<li>`
  - Restaurant Name : `<span>`
  - Restaurant Category : `<span>`

### Payment List (`/payment`)

Shows every payment one made, either should pay or should be paid.

- Should Pay : `<ul>`; shows every payment with the information of the same receiver merged.
- Should be Paid : `<ul>`; shows every payment with the information of the same sender merged.

## Backend Design Detail

[Model Design](Model-Design.md)

## Implementation Plan

### Basic Project Structure

#### Frontend Project

- Task
  1. Make new Angular Frontend Project
  1. Enter basic information of our Service (e.g. name)
  1. Generate Angular services and components including a routing module
- Iteration
  - Sprint 3
- Time Estimated
  - 1 hour

#### Backend Project

- Task
  1. Make new Django Backend Project
  1. Enter basic information of our Service (e.g. name)
  1. Generate Django apps, models and controllers
  1. Generate and migrate database
  1. If possible, generate Websocket app, too
- Iteration
  - Sprint 3
- Time Estimated
  - 1 hour

#### Basic Deployment Settings

- Task
  1. Write basic Dockerfile for Django application
  1. Write docker-compose wrapping Django, Caddy, and PostgreSQL containers
  1. Write CI configuration for Travis-CI
  1. If possible, write automatic deployment script for Angular application
- Iteration
  - Sprint 3
- Time Estimated
  - 2 hours

### Sign up and Sign in

#### User Model

- Task
  1. Generate User model consisting of ID, name, and password
  1. Implement authentication with user ID and password
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

#### Login View

- Task
  1. Generate Login component and User Service
  1. Implement Login request in User service
  1. Implement Login view in Login component
- Iteration
  - Sprint 3
- Time Estimated
  - 3 hours

### Party

#### Party Model

- Task
  1. Generate Party model consisting of name, leader, and members
  1. Implement Creating Party API
  1. Implement Listing Party API
  1. Implement Joining Party API
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

#### Making Party

- Task
  1. Generate Party component and Party Service
  1. Implement Creating Party request in Party Service
  1. Implement Party view in Party component
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

#### Joining Party

- Task
  1. Generate Lobby component
  1. Implement Listing Party request in Party Service
  1. Implement Joining Party request in Party Service
  1. Implement Lobby view
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

## Testing Plan

### Unit Testing

We will test every components and modules as implementation progresses. We will use the following frameworks and expect the code coverage is over 70%.

- Angular2: Jasmine & Karma
- Django: Python unit test

### Functional Testing

We will test all APIs by following frameworks. Since we use WebSocket, we will also make functional testing for that protocol.

- Angular2: Jasmine & Karma
- Django: Python unit test
- WebSocket protocol: Python unit test

### Acceptance & Integration Testing

As the goal of our project is to solve the real issues in the CSE club room, we would make much importance of beta testing. We will perform it with the help of our expected users, CSE students who try to order delivery food in CSE club room.

Since we use WebSocket API, providing mocks is hard. So we will do integration testing just like functional test which the mock does not exist. We will check front and backend integrated well.

- Acceptance(Beta): by CSE students who try to order delivery food
- Angular2: Jasmine & Karma
- Django: Python unit test
