# Sprint 1

## Major Difficulties

- **UI Design.** The screens we have to make are far many as we expected.
- **The range covered by the project.** Situations like restaurant conflicts, menu conflicts, and designation of who pays for the meal are happening every day, and are we covering (possibly not happened so far) all situations? We concluded that we aim to cover everything possible, but considering these situations are happening all the time we first focus on the mandatory features to test the service early.
- **Role distributing.**

## Contributions

We altogether discussed what to cover in our project and what to write for the specification. Followings are the main writers of each section of the requirements and specifications:

- Project Abstract: Yeonghyeon Kim, Kangwook Lee
- Customer: Hyemin Kim
- Competitive Landscape: Hyemin Kim
- User Stories: Kangwook Lee, Yeonghyeon Kim, Hyemin Kim, Hyunsuk Choo
- UI Requirements drawing: Hyunsuk Choo

Sprint Report is written by Yeonghyeon Kim.

# Sprint 2

## Revision

### Project Requirements and Specification

- Updated User stories
  - Sign in
  - Sign out
- Updated User Interface Requirements
  - Draw again with draw.io

## Progress

- Major Difficulties

  - **Specifying design** - Checking for any missing parts of the design and making an agreement when each member have different imagined designs.  
  - **Devising Architecture** - Making decisions about what framework to use and whether to use a WebSocket or not. 

- Contributions

  - Testing plan: Hyemin Kim
  - Backend schema, API: Kangwook Lee
  - Fronted class planning: Yeonghyeon Kim, Hyunsuk Choo
  - View diagram: Hyunsuk Choo

  We altogether discussed what to write for Design & Planning and which part of the Requirements & Specification to modify.

  Sprint Report is written by Hyemin Kim.


# Sprint 3

## Revision

* Updated Design & Planning 
  * Model Design
  * View Design

## Progress

#### Major Difficulties

* Dependency design 
* Modifications sharing
* Role distributing

#### Contributions

* Backend: Kangwook Lee
  * Party model
  * PartyState model
  * Party view
  * User authentication(signup, signin, signout view)
  * Websocket consumer
  * Redis cache setting
  * Dependency update(django_redis, django_channels)

* Frontend
  * Service
    * UserService implementation: Yeonghyeon Kim 
    * PartyService implementation: Hyunsuk Choo

  * Component  
    * SignInComponent: Yeonghyeon Kim
    *  LobbyComponent(in progress): Hyunsuk Choo 
    *  LobbyListItemComponent: Hyunsuk Choo
    *  PartyComponent(in progress) : Hyemin Kim

    ![img](img/sprint3/component-dependency.png)



* Design & Planning update: Kangwook Lee

#### Test Coverage

* Tool: CircleCI, Codecov
* view of the test progress using CircleCI 

![img](img/sprint3/circleci.png)

* The overall coverage metric

![img](img/sprint3/codecov.png)

* The list of classes with lowest coverage: No class. The coverage of every class is 100%.



Sprint Report is written by Hyemin Kim

# Sprint 4

## Revision

* Updated Design & Planning 
  * Model Design
  * View Design
* Updated Project Requirements & Specification
  * User Story

## Progress

#### Major Difficulties

* Component Dependency design 
* Role distributing
* Menu Assign Algorithm
* WebSocket

#### Contributions

* Backend : Kangwook Lee
  * Custom User model
  * Menu model
  * Restaurant model
  * Party Detail view
  * Menu Assigning
  * Dependency update(django_channels)

* Frontend
  * Service
    * PartyService WebSocket implementation: Yeonghyeon Kim

  * Component  
    * LobbyComponent : Hyunsuk Choo, Kangwook Lee
    * PartyComponent Refactoring : Yeonghyeon Kim

  * Setting
    * Proxy : Yeonghyeon Kim
    * CSRF : Yeonghyeon Kim
    * User Authentication : Yeonghyeon Kim

  * Component Dependency Graph : Hyunsuk Choo

  ![img](img/sprint4/component-dependency.png)

* User Story : Hyemin Kim

* Design & Planning update : Yeonghyeon Kim

#### Test Coverage

* Tool: CircleCI, Codecov
* view of the test progress using CircleCI 

![img](img/sprint4/circleci.png)

* The overall coverage metric

![img](img/sprint4/codecov-1.png)
![img](img/sprint4/codecov-2.png)

* The list of classes with lowest coverage: auth.guard.ts

https://github.com/swsnu/swpp18-team5/releases/tag/sprint4

Sprint Report is written by Hyunsuk Choo

# Sprint 5

## Revision

* Updated Design & Planning 
  * Deployment Architecture

## Progress

#### Major Difficulties

* Frontend Component Dependency - We had too much dependency with each component. To lower dependency, we decided to reconstruct frontend using input and output
* Deployment Using Docker and Docker Compose
* Frontend Testing
* Implementing Major Features

#### Contributions

* Deployment Using Docker and Docker-compose : Kangwook Lee

* Backend : Kangwook Lee
  * Payment model
  * Party Phase Transition
  * Fixing Caddyfile
  * Code Refactoring

* Frontend
  * Code Refactoring (Reconstruction) : Kangwook Lee

  * Service
    * PartyService WebSocket implementation: Yeonghyeon Kim

  * Component
    * Sign Up Component : Hyemin Kim
    * Choosing Restaurant Component : Hyemin Kim
    * Choosing Menu Component : Yeonghyeon Kim
    * Ordering Component : Yeonghyeon Kim
    * Ordered Component : Yeonghyeon Kim

  * Testing : Yeonghyeon Kim

  * CSS : Hyunsuk Choo

* Design & Planning update : Kangwook Lee

#### Test Coverage

* Tool: CircleCI, Codecov
* view of the test progress using CircleCI 

![img](img/sprint5/circleci.png)

* The overall coverage metric

![img](img/sprint5/codecov-1.png)
![img](img/sprint5/codecov-2.png)
![img](img/sprint5/codecov-3.png)
![img](img/sprint5/codecov-4.png)

* The list of classes with lowest coverage: auth.guard.ts, party.service.ts, websocket.service.ts

## Deployment

#### https://www.moyobob.me

#### SSL Test

![img](img/sprint5/ssl-test.png)

#### HSTS

We disabled HSTS just for now, because this is not final release yet, so we cannot know whether we should change API endpoints.

Sprint Report is written by Hyunsuk Choo

