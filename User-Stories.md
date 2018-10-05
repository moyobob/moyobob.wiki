[What is User Story?](https://en.wikipedia.org/wiki/User_story)

[Examples of User Story and Acceptance Test](https://rubygarage.org/blog/clear-acceptance-criteria-and-why-its-important#article_title_5)

[User]: Specification#유저
[Party]: Specification#팟
[Party]: Specification#팟
[Choosing Restaurant]: Specification#음식점-선정
[Choosing Menu]: Specification#메뉴-선정
[Ordering]: Specification#주문
[Ordered]: Specification#주문-완료
[Payment and Collection]: Specification#결제-및-수금
[Party Leader]: Specification#팟장
[Group]: Specification#그룹
[Restaurant]: Specification#음식점
[Menu]: Specification#메뉴
[Party page]: UI-Specification#팟
[Choosing Restaurant page]: UI-Specification#음식점-고르기
[Groups page]: UI-Specification#그룹
[Create Group page]: UI-Specification#그룹-추가

## 그룹 생성

- As a [User], I want to create a new [Group], so that I can invite people to my group.
1. Given that I'm a registered user
1. When I open the [Groups page]
1. Then the system shows the list of groups I joined
1. And the system shows Create Group button
1. When I click the Create Group button
1. Then the system leads me to [Create Group page]
1. When I fill in the group information such as group name, brief information, etc
1. And I click the Create button
1. Then the system create a new group with the submitted information
1. And the system leads me to [Groups page]
1. Then I can see the created group on the group list

## 음식점 고르기

- As a [Party Leader], I want to gather [Restaurant] preference of other [User]s in [Party], so that I can confirm what [Restaurant] to order.
1. Given that I'm a [Party Leader] already participating in [Party]
1. And the [Party] I joined is in state of [Choosing Restaurant]
1. When I open the [Party Page]
1. Then the system leads me to [Choosing Restaurant page]
1. And the system shows search bar for searching [Restaurant]s
1. When each [User]s in the [Party] choose prefered [Restaurant]s
1. Then the system shows the list of chosen [Restaurant]s in most prefered one on top
1. When I, the [Party Leader], select one of the [Restaurant]
1. Then the system shows me confirmation pop-up
1. When I click on confirm
1. Then the system fixes the [Restaurant] to our [Party]
1. And the system leads the [Party]'s state to Choosing Menu

## 도착 완료
* As a [Party Leader], I want to inform to the system that the meal has arrived and designate a [User] who paid for the meal.

1. Given that I am a [Party Leader] already participating in [Party]
1. And the [Party] I am participating is in state of [Ordered]
1. When I open the [Party page]
1. Then the system shows a button that reads "Arrival Complete"
1. When I click on that button
1. Then the system shows a list of all [User]s participating in [Party]
1. When I select a [User] who paid
1. Then the system requests every [User] except the designated user to send respective amount of money

## 결제 및 수금

* As a user who paid for the meal, I want to request a money retrieval.

1. Given that I am a user already participating in [Party]
1. And the Party I am participating is in state of [Payment and Collection]
1. When I open the [Party Page]
1. Then the system shows for me buttons that read "Payment Complete" to every other [User]
1. And the system shows for others the related information
1. When I click on a "Payment Complete" button of a specific [User]
1. Then the system hides the request for that [User]
1. And the system shows for me and that [User] a Payment Complete message
