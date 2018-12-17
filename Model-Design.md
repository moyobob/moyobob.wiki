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
  - [Payment](#payment)
  - [PartyRecord](#partyrecord)
- [In Cache](#in-cache)
  - [PartyState](#partystate)
    - [PartyPhase](#partyphase)
    - [MenuEntries](#menuentries)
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
[Payment]: #payment
[PartyRecord]: #partyrecord
[In Cache]: #in-cache
[PartyState]: #partystate
[PartyPhase]: #partyphase
[MenuEntries]: #menuentries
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

### Payment

- user: ForeignKey of [User]
- paid_user: ForeignKey of [User]
- menu: ForeignKey of [Menu]
- price: IntegerField
- resolved: BooleanField
- party_record: ForeignKey of [PartyRecord]

### PartyRecord

- name: CharField
- type: SmallIntegerField
- location: CharField
- leader: ForeignKey of [User]
- since: DateTimeField
- until: DateTimeField
- members: ManyToManyField of [User]
- restaurant: ForeignKey of [Restaurant]
- paid_user: ForeignKey of [User]
- payments: related name of [Payment]

## In Cache

Models stored in Redis Cache

### PartyState

PartyState is stored in Cache, not DB

cache key: `party:{id}`

- id: integer, same as [Party]'s id
- phase: [PartyPhase]
- restaurant_id: id of [Restaurant] (Nullable)
- restaurant_votes: list of tuple ([User]'s id, [Restaurant]'s id)
- member_ids: list of [User]'s id
- paid_user_id: id of [User] (Nullable)
- menu_entries: [MenuEntries]
- menu_confirmed_user_ids: list of [User]'s id

#### PartyPhase

extends integer, and works like enum

- values
  - `0`: ChoosingRestaurant
  - `1`: ChoosingMenu
  - `2`: Ordering
  - `3`: Ordered
  - `4`: PaymentAndCollection

#### MenuEntries

list of tuple (id: integer, [Menu]'s id, quantity: integer, list of [User]'s id)

## API

### RESTful API

- Status Code
  - `200`: Ok
  - `400`: Bad request
  - `403`: Forbidden or Not authorized
  - `404`: Not found
  - `405`: Method not allowed
- `/api/signin/`
  - `POST`: Sign in
    - Request: email and password of [User]
    - Response: [User]
- `/api/signup/`
  - `POST`: Sign up
    - Request: username, email, and password of [User]
    - Response: Empty
- `/api/user/`
  - `GET`: Get detail of current user
    - Request: Empty
    - Response: [User]
- `/api/user/<int:user_id>/`
  - `GET`: Get detail of user
    - Request: Empty
    - Response: [User]
- `/api/party/`
  - `GET`: Get list of parties
    - Request: Empty
    - Response: list of [Party]
  - `POST`: Create a new party
    - Request: name, type, and location of [Party]
    - Response: [Party]
- `/api/party/<int:party_id>/`
  - `GET`: Get detail of party
    - Request: Empty
    - Response: [Party]
  - `DELETE`: End the party
    - Request: Empty
    - Response: Empty
- `/api/group/`
  - `GET`: Get list of groups
    - Request: Empty
    - Response: list of [Group]
  - `POST`: Create a new group
    - Request: Empty
    - Response: [Group]
- `/api/group/<int:group_id>/`
  - `GET`: Get detail of group
    - Request: Empty
    - Response: [Group]
  - `PUT`: Edit detail of group
    - Request: [Group]
    - Response: [Group]
  - `DELETE`: Delete group
    - Request: Empty
    - Response: Empty
- `/api/restaurant/`
  - `GET`: Get list of restaurant
    - Request: Empty
    - Response: list of [Restaurant]
  - `POST`: Create a new restaurant
    - Request: [Restaurant]
    - Response: [Restaurant]
- `/api/restaurant/<int:restaurant_id>/`
  - `GET`: Get detail of restaurant
    - Request: Empty
    - Response: [Restaurant]
  - `PUT`: Edit restaurant
    - Request: [Restaurant]
    - Response: [Restaurant]
  - `DELETE`: Delete restaurant
    - Request: Empty
    - Response: Empty
- `/api/restaurant/<int:restaurant_id>/menu/`
  - `GET`: Get list of menu
    - Request: Empty
    - Response: list of [Menu]
  - `POST`: Create a new menu
    - Request: [Menu]
    - Response: [Menu]
- `/api/menu/<int:menu_id>/`
  - `GET`: Get detail of menu
    - Request: Empty
    - Response: [Menu]
  - `PUT`: Edit menu
    - Request: [Menu]
    - Response: [Menu]
  - `DELETE`: Delete menu
    - Request: Empty
    - Response: Empty
- `/api/party_records/`
  - `GET`: Get list of the user's party records
    - Request: Empty
    - Response: list of [PartyRecord]
- `/api/payments/`
  - `GET`: Get list of the user's unresolved payments
    - Request: Empty
    - Response: list of [Payment]
- `/api/collections/`
  - `GET`: Get list of the user's unresolved collections
    - Request: Empty
    - Response: list of [Payment]
- `/api/resolve_payment/<int:payment_id>/`
  - `GET`: Resolve the payment if the user is the paid user of the payment
    - Request: Empty
    - Response: Empty

### Websocket API

JSON formatted protocol

Endpoint: `/ws/party/`

#### Command

Command is an action from frontend to backend

- PartyJoin
  - `command`: `"party.join"`
  - `party_id`: integer
  - Response: StateUpdate
  - Error: InitiallyNotJoined, InvalidDataError, InvalidPartyError, AlreadyJoinedError
- PartyLeave
  - `command`: `"party.leave"`
  - `party_id`: integer
  - Response: Nothing
  - Error: InvalidDataError, InvalidPartyError, NotJoinedError
- PartyDelete
  - `command`: `"party.delete"`
  - Response: PartyDelete
  - Error: NotJoinedError, NotAuthorizedError
- ToChoosingMenu
  - `command`: `"to.choosing.menu"`
  - `restaurant_id`: integer
  - Response: StateUpdate
  - Error: InvalidDataError, NotJoinedError, InvalidRestaurantError, CommandNotAllowedError, NotAuthorizedError
- ToOrdering
  - `command`: `"to.ordering"`
  - Response: StateUpdate
  - Error: InvalidDataError, NotJoinedError, CommandNotAllowedError, NotAuthorizedError
- ToOrdered
  - `command`: `"to.ordered"`
  - Response: StateUpdate
  - Error: InvalidDataError, NotJoinedError, CommandNotAllowedError, NotAuthorizedError
- ToPayment
  - `command`: `"to.payment"`
  - `paid_user_id`: integer
  - Response: StateUpdate
  - Error: InvalidDataError, NotJoinedError, InvalidUserError, CommandNotAllowedError, NotAuthorizedError
- RestaurantVoteToggle
  - `command`: `"restaurant.vote.toggle"`
  - `restaurant_id`: integer
  - Response: RestaurantVote, RestaurantUnvote
  - Error: InvalidDataError, NotJoinedError, InvalidRestaurantError, CommandNotAllowedError
- MenuCreate
  - `command`: `"menu.create"`
  - `menu_id`: integer
  - `quantity`: integer
  - `user_ids`: list of integer
  - Response: MenuCreate
  - Error: InvalidDataError, NotJoinedError, InvalidMenuError, InvalidUserError, CommandNotAllowedError
- MenuUpdate
  - `command`: `"menu.update"`
  - `menu_entry_id`: integer
  - `quantity`: integer
  - `add_user_ids`: list of integer
  - `remove_user_ids`: list of integer
  - Response: MenuUpdate
  - Error: InvalidDataError, NotJoinedError, InvalidMenuEntryError, InvalidUserError, CommandNotAllowedError
- MenuDelete
  - `command`: `"menu.delete"`
  - `menu_entry_id`: integer
  - Response: MenuDelete
  - Error: InvalidDataError, NotJoinedError, InvalidMenuEntryError, CommandNotAllowedError
- MenuConfirmToggle
  - `command`: `"menu.confirm.toggle"`
  - Response: MenuConfirm, MenuUnconfirm
  - Error: NotJoinedError, CommandNotAllowedError

#### Event

Event is an reply from backend to frontend and a communication in-between backend

- InvalidCommandError
  - `type`: `"error.invalid.command"`
- InvalidDataError
  - `type`: `"error.invalid.data"`
- InvalidUserError
  - `type`: `"error.invalid.user"`
- InvalidPartyError
  - `type`: `"error.invalid.party"`
- InvalidRestaurantError
  - `type`: `"error.invalid.restaurant"`
- InvalidMenuError
  - `type`: `"error.invalid.menu"`
- InvalidMenuEntryError
  - `type`: `"error.invalid.menu.entry"`
- NotJoinedError
  - `type`: `"error.not.joined"`
- NotAuthorizedError
  - `type`: `"error.not.authorized"`
- AlreadyJoinedError
  - `type`: `"error.already.joined"`
- CommandNotAllowedError
  - `type`: `"error.command.not.allowed"`
- InitiallyNotJoined
  - `type`: `"initial.not.joined"`
- PartyJoin
  - `type`: `"party.join"`
  - `user_id`: integer
- PartyLeave
  - `type`: `"party.leave"`
  - `user_id`: integer
- PartyDelete
  - `type`: `"party.delete"`
- RestaurantVote
  - `type`: `"restaurant.vote"`
  - `user_id`: integer
  - `restaurant_id`: integer
- RestaurantUnvote
  - `type`: `"restaurant.unvote"`
  - `user_id`: integer
  - `restaurant_id`: integer
- MenuCreate
  - `type`: `"menu.create"`
  - `menu_entry_id`: integer
  - `menu_id`: integer
  - `quantity`: integer
  - `user_ids`: list of integer
- MenuUpdate
  - `type`: `"menu.update"`
  - `menu_entry_id`: integer
  - `quantity`: integer
  - `add_user_ids`: list of integer
  - `remove_user_ids`: list of integer
- MenuDelete
  - `type`: `"menu.delete"`
  - `menu_entry_id`: integer
- MenuConfirm
  - `type`: `"menu.confirm"`
  - `user_id`: integer
- MenuUnconfirm
  - `type`: `"menu.unconfirm"`
  - `user_id`: integer
- StateUpdate
  - `type`: `"state.update"`
  - `state`: [PartyState]
- LeaderChange
  - `type`: `"leader.change"`
  - `user_id`: integer
