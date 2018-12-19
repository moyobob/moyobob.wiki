# Eat with Moybob!

## Abstract & Motivation

Every day in the SNU CSE club room, some problems happen repeatedly. Those are about ordering food delivery. Nearby student restaurants are not popular, so many students eat delivery food. They used to say, ‘I want somebody to develop for our mealtimes’. So we did. **_Moyobob_ will be a wonderful service for everyone who would like to eat delivery foods together. It will make the procedure more convenient and efficient.**

## System Architecture

### Deployment Architecture

![Deployemnt Architecture](img/deployment-architecture.png)

1. Docker and Docker-Compose for deploying
    - Easy to deploy
    - Easy to scale (scale up with Docker Swarm)
1. Uvicorn for ASGI
    - Blazing Fast ASGI Server
    - Supports Websocket
1. Caddy for Web Server
    - Easy configuration
    - Automatic HTTPS

#### HTTPS

![HTTPS](img/final/https.png)

![SSL Test](img/final/ssl-test.png)

- Dedicatied domain www.moyobob.me
- Full HTTPS support with Caddy
  - 'A' rated by Qualys SSL Test

#### Docker

![Docker Hub](img/final/docker-hub.png)

![Docker Automated Build](img/final/docker-automated-build.png)

- Easy and Fast Deployment with Docker
- Docker Image is built with Docker Hub Automated Build

### Backend Architecture

![Backend Architecture](img/backend-architecture.png)

1. Websocket with Django Channels
1. Cache with Redis
1. DB with PostgreSQL

### Frontend Architecture

![Frontend Architecture](img/frontend-architecture.png)

1. Websocket with rsjs
1. Angular's Service-Component System

## Testing

### Continuous Integration

![CircleCI](img/final/circleci.png)

- Automated testing & building on every push
- Seperated Frontend and Backend testing

### Code Coverage

![Codecov](img/final/codecov.png)

- Tracking code and branch coverage with Codecov
- Coverage report is uploaded by CircleCI automatically

## User Interface

_Image Here_

## Future Work

1. Link with messenger like Slack and KakaoTalk
1. Add review of restaurant and menu feature
1. Improve service design