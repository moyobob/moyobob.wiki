[What is User Story?](https://en.wikipedia.org/wiki/User_story)

[Examples of User Story and Acceptance Test](https://rubygarage.org/blog/clear-acceptance-criteria-and-why-its-important#article_title_5)

[User]: https://github.com/swsnu/swpp18-team5/wiki/Specification#유저
[Party]: https://github.com/swsnu/swpp18-team5/wiki/Specification#팟
[Party Leader]: https://github.com/swsnu/swpp18-team5/wiki/Specification#팟장
[Group]: https://github.com/swsnu/swpp18-team5/wiki/Specification#그룹
[Restaurant]: https://github.com/swsnu/swpp18-team5/wiki/Specification#음식점
[Menu]: https://github.com/swsnu/swpp18-team5/wiki/Specification#메뉴
[Party page]: https://github.com/swsnu/swpp18-team5/wiki/UI-Specification#팟
[Choosing Restaurant page]: https://github.com/swsnu/swpp18-team5/wiki/UI-Specification#음식점-고르기
[Groups page]: https://github.com/swsnu/swpp18-team5/wiki/UI-Specification#그룹
[Create Group page]: https://github.com/swsnu/swpp18-team5/wiki/UI-Specification#그룹-추가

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
1. Given that I'm a [Party Leader] already participated in [Party]
1. And the [Party] I joined is in state of Choosing Restaurant
1. When I open the [Party Page]
1. Then the system leads me to [Choosing Restaurant page]
1. And the system shows search bar for searching [Restaurant]s
1. When each [User]s in the [Party] choose prefered [Restaurant]s
1. Then the system shows the list of chosen [Restaurant]s in most prefered one on top
1. When I, the [Party Leader], select one of the [Restaurant]
1. Then the system shows me confirmation pop-up
1. When I click on confirm
1. Then the system saves the [Restaurant] to our [Party]
1. And the system leads the [Party]'s state to Choosing Menu
