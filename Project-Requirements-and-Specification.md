# Moyobob

Requirements and Specification Document  
2018-10-08, version 1.0

## Revisions

- 1.0 2018-10-08 - initial document :tada:

## Project Abstract

Students who spend most of the time in the CSE club room usually do not go to the school restaurant but order a delivery meal together. In circumstances where many people gather to eat together at the same place, problems like the following occur:

- How to gather people to eat together
  - Someone needs to have enough people("party") to eat together because one or two might be inefficient.
  - When Someone who is not in the CSE student room wants to join the party, he/she should ask the people in the room in advance.
- Choosing a restaurant and picking menus
  - Someone must search for the flyer to find the restaurant list.
  - Each person has a preferred and/or disliked restaurant and they have to choose a restaurant among them.
  - They must look at the flyer to get the information like the menus they can order, the cost they have to pay etc.
- Ordering by call
  - Someone has to ask every person's menu and inform to the restaurant.
- Payment
  - Each person has to remember what he/she ordered and how much he/she have to pay, and the person who paid for the entire meal has to retrieve some amount of money for every person.

Web service __Moyobob__ aims to offer services that ease the procedure of gathering people, choosing the restaurant and the menus, ordering foods, and collecting the bill, when people gather to eat delivery foods at the student room, the club room, the lab etc.

컴퓨터공학부 학생과방에서 주로 생활하는 학생들은 점심, 저녁 시간에 식당에서 밥을 먹지 않고 보통 다른 사람들과 함께 배달 음식을 주문해 먹습니다. 많은 수의 사람들이 같은 장소에서 자주 시켜먹는 특수한 상황에서, 다음과 같은 문제점들이 발생합니다:

- 같이 먹을 사람을 모으는 문제
  - 한두명이서 시켜먹기에는 효율이 떨어지기 때문에 보통 같이 먹을 _팟_ 을 구해야합니다.
  - 과방에 없는 사람이 과방에서 진행중인 팟에 참여하려면 미리 과방에 있는 사람들에게 자신을 넣어달라고 부탁해야합니다.
- 음식점과 메뉴 선정의 문제
  - 전단지를 뒤져서 음식점을 찾아야합니다.
  - 보통 각자 싫어하는 음식점과 선호하는 음식점이 있고 그 중 하나를 정해야합니다.
  - 음식점에 어떤 메뉴가 있고 가격이 얼마인지도 전단지를 봐야합니다.
- 음식점으로의 전화 주문의 문제
  - 사람들의 메뉴를 일일히 물어보고 모아서 음식점에 전달해야합니다.
- 결제의 문제
  - 사람들은 자신이 각자 어떤 메뉴를 먹어서 얼마를 내야하는지 기억해야 하고, 결제한 사람은 각자에게 그 돈을 받아내야합니다.

웹 서비스 __모여밥__ 은 과방, 동아리방, 연구실 등 에서 사람들이 같이 모여 배달음식을 먹을 때, 사람을 모으고, 메뉴를 정하고, 메뉴를 모아 주문하고, 결제한 사람이 수금하기 쉽도록 하는 서비스를 제공하고자 합니다.

## Customer
- __Moyobob__ is a service for people who eat delivery foods everyday in SNU CSE student room.
- But we also concern about scalability to other groups like other departments or circles. __Moyobob__ aims to be a service for everyone who would like to eat delivery foods together.

## Competitive Landscape
- SimpleRemittanceApp (e.g.Toss, KakaoPay)
  - differentiated by giving functions for organizing people and decision making(choosing restaurant, menu).

- DeliveryApp (e.g.Yogiyo, Baemin)
  - differentiated by giving functions for organizing people and collecting a bill.

- MessengerApp (e.g.KakaoTalk, Slack)
  - differentiated by giving functions for decision making and collecting a bill.

## [User Stories](https://github.com/swsnu/swpp18-team5/wiki/User-Stories)

[페이지 참조](https://github.com/swsnu/swpp18-team5/wiki/User-Stories)

## User Interface Requirements

![Storyboard](storyboard.png)
