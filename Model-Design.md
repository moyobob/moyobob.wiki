# Model Design

- [In DB](#in-db)
  - [Party](#party)
    - [PartyType](#partytype)
  - [Group](#group)
    - [GroupType](#grouptype)
    - [GroupPublicity](#grouppublicity)
  - [User](#user)
    - [Account](#account)
  - [Restaurant](#restaurant)
  - [Menu](#menu)
- [In Cache](#in-cache)
  - [PartyState](#partystate)
    - [PartyPhase](#partyphase)
- [API](#api)
  - [RESTful API](#restful-api)
  - [Websocket API](#websocket-api)
    - [Data](#data)
      - [UserData](#userdata)
      - [PartyPhaseData](#partyphasedata)
      - [RestaurantData](#restaurantdata)
      - [RestaurantVoteData](#restaurantvotedata)
      - [MenuData](#menudata)
      - [MenuAssignData](#menuassigndata)
      - [PartyData](#partydata)
    - [Event](#event)
      - [PartyJoined](#partyjoined)
      - [PartyLeft](#partyleft)
      - [PartyStateUpdated](#partystateupdated)
      - [RestaurantVoted](#restaurantvoted)
      - [MenuProposed](#menuproposed)
      - [MenuAssigned](#menuassigned)

[In DB]: #in-db
[Party]: #party
[PartyType]: #partytype
[Group]: #group
[GroupType]: #grouptype
[GroupPublicity]: #grouppublicity
[User]: #user
[Account]: #account
[Restaurant]: #restaurant
[Menu]: #menu
[In Cache]: #in-cache
[PartyState]: #partystate
[PartyPhase]: #partyphase
[API]: #api
[RESTful API]: #restful-api
[Websocket API]: #websocket-api
[Data]: #data
[UserData]: #userdata
[PartyPhaseData]: #partyphasedata
[RestaurantData]: #restaurantdata
[RestaurantVoteData]: #restaurantvotedata
[MenuData]: #menudata
[MenuAssignData]: #menuassigndata
[PartyData]: #partydata
[Event]: #event
[PartyJoined]: #partyjoined
[PartyLeft]: #partyleft
[PartyStateUpdated]: #partystateupdated
[RestaurantVoted]: #restaurantvoted
[MenuProposed]: #menuproposed
[MenuAssigned]: #menuassigned


## In DB

Models stored in SQL Database

### Party

- name: string
- state: id of [PartyState]
- type: [PartyType]
- location: string
- leader: ForeignKey of [User]
- since: datetime

#### PartyType

extends SmallIntegerField, and works like enum

- values
  - `0`: Public Party
  - `1`: Group-Opened Party
  - `2`: Closed Party

### Group

- name: string
- description: string
- type: [GroupType]
- publicity: [GroupPublicity]
- leader: ForeignKey of [User]
- members: ForeignKey of [User] (ManyToMany)

#### GroupType

extends SmallIntegerField, and works like enum

- values
  - `0`: Public
  - `1`: Private

#### GroupPublicity

extends SmallIntegerField, and works like enum

- values
  - `0`: Free
  - `1`: Admission Needed

### User

- id: string
- username: string
- email: string
- phone: string (Nullable)
- accounts: [Account]

#### Account

custom field

- name: string
- bank: string
- account: string

### Restaurant

- name: string
- category: [Category]
- phone: string
- service_time_from: time
- service_time_to: time
- menus: ForeignKey of [Menu] (ManyToMany)

### Menu

- name: string
- price: integer

## In Cache

Models stored in Redis Cache

### PartyState

PartyState is stored in Cache, not DB

- _key_: id of [Party]
- phase: [PartyPhase]
- restaurant: id of [Restaurant] (Nullable)
- members: list of [User]'s id
- member_count: integer
- menus: map of [User]'s id and [Menu]'s id

#### PartyPhase

extends integer, and works like enum

- values
  - `0`: Choosing Restaurant
  - `1`: Choosing Menu
  - `2`: Ordering
  - `3`: Ordered
  - `4`: Payment and Collection

## API

### RESTful API

| Model        | API                   | GET                        | POST                    | PUT                  | DELETE            |
| ------------ | --------------------- | -------------------------- | ----------------------- | -------------------- | ----------------- |
| [Party]      | `/api/party`          | Get list of parties        | Create a new party      | X                    | X                 |
|              | `/api/party/:id`      | Get Websocket URL of party | X                       | X                    | End the party     |
| [Group]      | `/api/group`          | Get list of groups         | Create a new group      | X                    | X                 |
|              | `/api/group/:id`      | Get detail of group        | X                       | Edit detail of group | Delete group      |
| [User]       | `/api/signin`         | X                          | Sign in                 | X                    | X                 |
|              | `/api/signup`         | X                          | Sign up                 | X                    | X                 |
|              | `/api/user/:id`       | Get detail of user         | X                       | Edit detail of user  | X                 |
| [Restaurant] | `/api/restaurant`     | Get list of restaurant     | Create a new restaurant | X                    | X                 |
|              | `/api/restaurant/:id` | Get detail of restaurant   | X                       | Edit restaurant      | Delete restaurant |

### Websocket API

JSON formatted protocol

#### Data

##### UserData

- id: integer
- username: string

##### PartyPhaseData

- phase: integer
  - `0`: Choosing Restaurant
  - `1`: Choosing Menu
  - `2`: Ordering
  - `3`: Ordered
  - `4`: Payment and Collection

##### RestaurantData

- id: integer
- name: string

##### RestaurantVoteData

- user: [UserData]
- restaurant: [RestaurantData]

##### MenuData

- id: integer
- name: string

##### MenuAssignData

- menu: [MenuData]
- users: list of [UserData]

##### PartyData

- id: integer
- name: string
- phase: [PartyPhaseData]
- restaurant: [RestaurantData]
- members: list of [UserData]
- member_count: integer
- menus: [MenuAssignData]

#### Event

- event: string
- data: [Data]

##### PartyJoined

- event: `"party-joined"`
- data : [UserData]

##### PartyLeft

- event: `"party-left"`
- data: [UserData]

##### PartyStateUpdated

- event: `"party-state-updated"`
- data: [PartyData]

##### RestaurantVoted

- event: `"restaurant-voted"`
- data: [RestaurantVoteData]

##### MenuProposed

- event: `"menu-proposed"`
- data: [MenuData]

##### MenuAssigned

- event: `"menu-assigned"`
- data: [MenuAssignData]
