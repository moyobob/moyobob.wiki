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

팟 상태와 같은 정보는 유저의 입력에 따라 빠르게 변하고, 또 빠르게 변한 정보를 같은 파티에 속한 다른 유저들에게 real-time으로 업데이트해주어야 하기 때문에, Websocket과 Cache를 사용하기로 결정했다.

We decided to show information like party status, which needs to interact and be notified to users as they change the information, using Websocket and Cache.

### Frontend Architecture

![Frontend Architecture](frontend-architecture.png)

- Websocket with rxjs
- Angular's Service-Component system

## Implementation Plan

### Basic Project Structure

#### Frontend Project

- Task
  1. Make new Angular Frontend Project
  1. Enter basic informations of our Service (e.g. name)
  1. Generate Angular services and components including routing module
- Iteration
  - Sprint 3
- Time Estimated
  - 2 hours

#### Backend Project

- Task
  1. Make new Django Backend Project
  1. Enter basic informations of our Service (e.g. name)
  1. Generate Django apps, models and controllers
  1. Generate and migrate database
  1. If possible, generate Websocket app, too
- Iteration
  - Sprint 3
- Time Estimated
  - 2 hours

#### Basic Deployment Settings

- Task
  1. Write basic Dockerfile for Django application
  1. Write docker-compose wrapping Django, Caddy, and PostgreSQL containers
  1. Write CI configuration for Travis-CI
  1. If possible, write automatic deployment script for Angular application
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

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
  1. Implement Creating Party request
  1. Implement Listing Party request
  1. Implement Joining Party request
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

#### Making Party

- Task
  1. Generate Party component and User Service
  1. Implement Creating Party request in User Service
  1. Implement Listing Party request in User Service
  1. Implement Joining Party request in User Service
  1. Implement Party view in Party component
- Iteration
  - Sprint 3
- Time Estimated
  - 4 hours

### Group

TODO:

## Testing Plan
