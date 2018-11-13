# Model Design

- [In DB](#in-db)
  - [User](#user)
  - [Party](#party)
    - [PartyType](#partytype)
  - [Group](#group)
    - [GroupType](#grouptype)
    - [GroupPublicity](#grouppublicity)
  - [Restaurant](#restaurant)
  - [Menu](#menu)
  - [PaymentInformation](#paymentinformation)
- [In Cache](#in-cache)
  - [PartyState](#partystate)
    - [PartyPhase](#partyphase)
- [API](#api)
  - [RESTful API](#restful-api)
  - [Websocket API](#websocket-api)
    - [Command](#command)
    - [Event](#event)

[In DB]: #in-db
[User]: #user
[Party]: #party
[PartyType]: #partytype
[Group]: #group
[GroupType]: #grouptype
[GroupPublicity]: #grouppublicity
[Restaurant]: #restaurant
[Menu]: #menu
[PaymentInformation]: #paymentinformation
[In Cache]: #in-cache
[PartyState]: #partystate
[PartyPhase]: #partyphase
[API]: #api
[RESTful API]: #restful-api
[Websocket API]: #websocket-api
[Command]: #command
[Event]: #event

## In DB

Models stored in SQL Database

### User

User object is provided by Django for authentication.

[Reference](https://docs.djangoproject.com/en/2.1/ref/contrib/auth/#django.contrib.auth.models.User)

Use email and password for authentication and username as nickname.

- email
- password
- username

### Party

- name: string
- type: SmallIntegerField with choces of [PartyType]
- location: string
- leader: ForeignKey of [User]
- since: datetime

#### PartyType

extends Enum

- values
  - `0`: InGroup
  - `1`: Private

### Group

- name: string
- description: string
- type: SmallIntegerField with choices of [GroupType]
- publicity: SmallIntegerField with choices of [GroupPublicity]
- leader: ForeignKey of [User]
- members: ManyToManyField of [User]

#### GroupType

extends Enum

- values
  - `0`: Public
  - `1`: Private

#### GroupPublicity

extends Enum

- values
  - `0`: Free
  - `1`: AdmissionRequired

### Restaurant

- name: string
- category: [Category]
- phone: string
- service_time_from: time
- service_time_to: time
- menus: ManyToManyField of [Menu]

### Menu

- name: string
- price: integer

### PaymentInformation

- user: OneToOneField of [User]
- phone_number: string (Nullable)
- bank: string (Nullable)
- account: string (Nullable)

## In Cache

Models stored in Redis Cache

### PartyState

PartyState is stored in Cache, not DB

cache key: `party:{id}`

- id: integer, same as [Party]'s id
- phase: [PartyPhase]
- restaurant: id of [Restaurant] (Nullable)
- members: list of [User]'s id
- menus: list of tuple of [User]'s id and [Menu]'s id

#### PartyPhase

extends integer, and works like enum

- values
  - `0`: ChoosingRestaurant
  - `1`: ChoosingMenu
  - `2`: Ordering
  - `3`: Ordered
  - `4`: PaymentAndCollection

## API

### RESTful API

| Model        | API                    | GET                        | POST                    | PUT                  | DELETE            |
| ------------ | ---------------------- | -------------------------- | ----------------------- | -------------------- | ----------------- |
| [Party]      | `/api/party/`          | Get list of parties        | Create a new party      | X                    | X                 |
|              | `/api/party/:id/`      | Get detail of party        | X                       | X                    | End the party     |
| [Group]      | `/api/group/`          | Get list of groups         | Create a new group      | X                    | X                 |
|              | `/api/group/:id/`      | Get detail of group        | X                       | Edit detail of group | Delete group      |
| [User]       | `/api/signin/`         | X                          | Sign in                 | X                    | X                 |
|              | `/api/signup/`         | X                          | Sign up                 | X                    | X                 |
|              | `/api/user/`           | Get detail of current user | X                       | Edit current user    | X                 |
|              | `/api/user/:id/`       | Get detail of user         | X                       | X                    | X                 |
| [Restaurant] | `/api/restaurant/`     | Get list of restaurant     | Create a new restaurant | X                    | X                 |
|              | `/api/restaurant/:id/` | Get detail of restaurant   | X                       | Edit restaurant      | Delete restaurant |

### Websocket API

JSON formatted protocol

Endpoint: `/ws/party/`

#### Command

Command is an action from frontend to backend

- PartyJoin
  - `command`: `"party.join"`
  - `party_id`: integer
- PartyLeave
  - `command`: `"party.leave"`
  - `party_id`: integer

#### Event

Event is an reply from backend to frontend and a communication in-between backend

- Error
  - `type`: `"error"`
  - `error`: string
- PartyJoin
  - `type`: `"party.join"`
  - `user_id`: integer
- PartyLeave
  - `type`: `"party.leave"`
  - `user_id`: integer
- MenuAssign
  - `type`: `"menu.assign"`
  - `user_id`: integer
  - `menu_id`: integer
- MenuUnassign
  - `type`: `"menu.unassign"`
  - `user_id`: integer
  - `menu_id`: integer
- StateUpdate
  - `type`: `"state.update"`
  - `state`: [PartyState]
