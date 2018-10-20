# Model Design

[Party]: #party
[PartyType]: #partytype
[PartyStatus]: #partystatus
[PartyStatusType]: #partystatustype
[Group]: #group
[GroupType]: #grouptype
[GroupPublicity]: #grouppublicity
[User]: #user
[Account]: #account
[Restaurant]: #restaurant
[Menu]: #menu

## Party

- name: string
- description: string
- status: id of [PartyStatus]
- type: [PartyType]
- leader: ForeignKey of [User]

## PartyType

extends SmallIntegerField, and works like enum

- values
  - `0`: Public Party
  - `1`: Group-Opened Party
  - `2`: Closed Party

## PartyStatus

PartyStatus is stored in Cache, not DB

- id: unique identifier
- type: [PartyStatusType]
- restaurant: id of [Restaurant] (Nullable)
- members: list of [User]'s id
- menus: map of [User]'s id and [Menu]'s id

## PartyStatusType

extends integer, and works like enum

- values
  - `0`: Choosing Restaurant
  - `1`: Choosing Menu
  - `2`: Ordering
  - `3`: Ordered
  - `4`: Payment and Collection

## Group

- name: string
- description: string
- type: [GroupType]
- leader: ForeignKey of [User]
- members: ForeignKey of [User] (ManyToMany)

## GroupType

extends SmallIntegerField, and works like enum

- values
  - `0`: Public
  - `1`: Private

## GroupPublicity

extends SmallIntegerField, and works like enum

- values
  - `0`: Free
  - `1`: Admission Needed

## User

- id: string
- username: string
- email: string
- phone: string (Nullable)
- accounts: ForeignKey of [Account] (ManyToOne) (Nullable)

## Account

- name: string
- bank: string
- account: string

## Restaurant

- name: string
- category: [Category]
- phone: string
- service_time: ?
- menus: ForeignKey of [Menu] (ManyToMany)

## Menu

- name: string
- price: integer
