# View Design

## Pages

화면의 계층구조와 각 화면에 속한 컴포넌트등을 정리

- [로그인](#로그인)
  - [회원가입](#회원가입)
- [공통](#공통)
  - [상단바](#상단바)
  - [좌측바](#좌측바)
- [로비](#로비)
  - [팟 추가](#팟-추가)
- [팟](#팟)
  - [음식점 선정](#음식점-선정)
  - [메뉴 선정](#메뉴-선정)
  - [주문](#주문)
  - [주문 완료](#주문-완료)
  - [수금](#수금)
  - [종료](#종료)
- [내 정보](#내-정보)
- [그룹 목록](#그룹-목록)
  - [그룹](#그룹)
    - [그룹 수정](#그룹-수정)
  - [그룹 찾기](#그룹-찾기)
  - [그룹 추가](#그룹-추가)
- [음식점 목록](#음식점-목록)
  - [음식점](#음식점)
    - [음식점 수정](#음식점-수정)
      - [메뉴 추가](#메뉴-추가)
  - [음식점 추가](#음식점-추가)
- [결제 정보 목록](#결제-정보-목록)

[로그인]: #로그인
[회원가입]: #회원가입
[공통]: #공통바
[상단바]: #상단바
[좌측바]: #좌측바
[로비]: #로비
[팟 추가]: #팟-추가
[팟]: #팟
[음식점 선정]: #음식점-선정
[메뉴 선정]: #메뉴-선정
[주문]: #주문
[주문 완료]: #주문-완료
[수금]: #수금
[종료]: #종료
[내 정보]: #내-정보
[그룹 목록]: #그룹-목록
[그룹]: #그룹
[그룹 추가]: #그룹-추가
[그룹 수정]: #그룹-수정
[음식점 목록]: #음식점-목록
[음식점]: #음식점
[음식점 추가]: #음식점-추가
[음식점 수정]: #음식점-수정
[메뉴 추가]: #메뉴-추가
[결제 정보]: #결제-정보

## Components

### Common

This will be shown in every page.

- Top Bar Component
- Side Bar Component

#### Top Bar Component

Vertical Scrolling should hide this component in mobile landscape.
- Logo
- Side Bar Button : when pressed, shows the [Side Bar].
- My Info Button : when pressed, moves to [User Info].

#### Side Bar Component

Shown when pressing Side Bar Button in [Top Bar] Component.

- Payment List Button : when pressed, moves to [Payment List].

### Lobby (`/party`)

The Main Page.

- Party List : Shows the party already joined at top. Clicking on a [Party] in the list moves to corresponding [Party].
  - Party Info
    - Party Name
    - Group Name
    - Number of Participants
    - Current State
    - etc ([Specification](Specification.md#팟))
  - Make Party Button : when pressed, moves to [Create Party].

#### Create Party (`/party/create`)

Can create [Party].

- Party Name
- Party Characteristic
  - Public
  - Protected
  - Private
- Group Name : should hide when [Party] is public
- Place to Eat
- Restaurant : Optional, [Party] starts with status [Selecting Menu] when provided
- etc ([Specification](Specification.md#팟))
- Submit Button : when pressed, creates a [Party], and moves to [the page of that Party](#Party).

### Party (`/party/:id`)

Provides the main features such as choosing menus. Different infos are shown with respect to participation status and party status.

- Shows regardless of participation status
  - Party Name
  - Group Name
  - Number of Participants
  - Restaurant Chosen: if not chosen, blank
  - etc
  - Lobby Button : pressing this button won't leave the party
  - Leave Button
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

- Search Restaurant : search with restaurant name and/or restaurant category.
  - Search Button : when pressed, moves to [Restaurant List]
- List of Selected Restaurant : most voted top
  - Pressing the restaurant votes for that restaurant.
  - Proceed Button : shown only to Party Leader, when pressed, restaurant selection is complete and moves to [Selecting Menu]

#### Selecting Menu Component

- User List : Users and their menus are shown, and mine should be the top. Pressing my list moves to [Menu List].
  - User Name
  - Menu : if no menus are chosen, shows the ? icon
  - Proceed Button : When every user presses the Proceed Button then the party status changes to [Ordering]

#### Ordering Component

- Payment Info
  - Users' name and price are shown for each menu
- Phone number for restaurant
- Ordered Button : shown only to Party Leader, when pressed, moves to [Ordered]

#### Ordered Component

- A message is shown to notify that the order is complete.
- Expected Time : Party Leader can put this. If not put, not shown.
- Payment Complete : shown only to Party Leader, when pressed, User List is shown, and selecting who paid for the meal moves to [Payment].

#### Payment Component

Shows the required amount of money to pay.

- how much one should pay
- the person who paid for the meal
- the means to pay the bill
  - Account Number etc; retrieved from user info or can register when the case is the user registered only for this party.
- menu one picked and the price

### Menu List

Every user can select his or her menu.

- List of chosen menu
  - Pressing menu assigns oneself to the menu.
- Add Menu Button
  - when pressed, shows the list of all menus of the restaurant.
  - Selecting one or more menus, selecting assignees (can be none) and pressing Add Button adds the menu with corresponding information.

### User Info (`/user/:username`)

Shows or modifies user information.

- Name
- E-mail
- Contact Info
- Payment Info
- Modify Button

### Restaurant List Component

List all restaurants or search for the specific restaurant.

- Search Bar
- Search Button
- List of Restaurants
  - Restaurant Name
  - Restaurant Category

### Payment List (`/payment`)

Shows every payment one made, either should pay or should be paid.

- Should Pay : shows every payment with the information of the same receiver merged.
- Should be Paid : shows every payment with the information of the same sender merged.
