# Moyobob

Design and Planning Document
2018/10/22,
Version 1.0

## Revision

- 1.0 2018-10-22 - initial document :tada:

## System Architecture

### Overall System Architecture

![System Architecture](system-architecture.png)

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

## Testing Plan
