[What is User Story?](https://en.wikipedia.org/wiki/User_story)

[Examples of User Story and Acceptance Test](https://rubygarage.org/blog/clear-acceptance-criteria-and-why-its-important#article_title_5)

[User]: Specification#유저
[Party]: Specification#팟
[Group-Opened Party]: Specification#그룹공개-팟
[Choosing Restaurant]: Specification#음식점-선정
[Choosing Menu]: Specification#메뉴-선정
[Ordering]: Specification#주문
[Ordered]: Specification#주문-완료
[Payment and Collection]: Specification#결제-및-수금
[Party Leader]: Specification#팟장
[Group]: Specification#그룹
[Restaurant]: Specification#음식점
[Menu]: Specification#메뉴

[Start Party page]: UI-Specification#팟-추가
[Party page]: UI-Specification#팟
[Choosing Restaurant page]: UI-Specification#음식점-고르기
[Groups page]: UI-Specification#그룹
[Create Group page]: UI-Specification#그룹-추가

## Sign Up

- As an unregistered person, I want to sign up, so that I can use the service.
1. Given that I'm an unregistered person
1. When I open the Lobby page
1. Then the system shows Sign Up button
1. When I click the Sign Up button
1. Then the system leads me to Sign Up page
1. When I fill in the user information such as id, name, and password
1. Then the system creates a [User] with the submitted information
1. And I am registered with the corresponding information

## Sign In
- As a registered [User], I want to sign in, so that I can use the service.
1. Given that I'm a registered [User]
1. And not signed in
1. When I open the Lobby page
1. Then the system shows Sign In button
1. When I click the Sign In button
1. Then the system leads me to Sign In page
1. When I fill in the correct id and password
1. Then the system approves the request to sign in
1. And leads me to Lobby page
1. And I am signed in

- Error Case

## Creating Group

- As a [User], I want to create a new [Group], so that I can invite people to my group.
1. Given that I'm a registered user
1. When I open the [Groups page]
1. Then the system shows the list of groups I joined
1. And the system shows Create Group button
1. When I click the Create Group button
1. Then the system leads me to [Create Group page]
1. When I fill in the group information such as group name, brief information, etc
1. And I click the Create button
1. Then the system creates a new group with the submitted information
1. And the system leads me to [Groups page]
1. Then I can see the created group on the group list

## Starting a new Party

- As a CSE student, I want gather people in CSE room, so that I can eat dinner with them.
1. Given I am already in CSE room
1. When I offer people in CSE room to join me and eat together
1. And I found some people to join me
1. Then I open Moyobob
1. When I click the Start Party button
1. Then the system shows [Start Party page]
1. When I fill in the party informations
1. And I set the party as [Group-Opened Party]
1. And I assign the party as CSE-room [Group]
1. And I click the Start button
1. Then the system create a new party with the submitted information
1. And the system leads me to the [Party page]
1. When I notify other people that I've created new [Party]
1. Then the other people open Moyobob
1. And they join the [Party]

## Joining a Group-Opened Party 

- As a [Group] member, I want to join a [Party], so that I can eat delivery food with them 

1. Given that I'm a [Group] member 
2. and the [Group] has a [Group-Opened Party] I can join now
3. When I open Lobby Page 
4. The system shows a list of parties I can join now and Create New Party button
5. When I click a [Party] I want to join
6. The system approves me to join that [Party] and leads me to [Party page]

## Choosing Restaurant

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

## Choosing Menus (add a menu)

- As a [Party] member, I want to select a [Menu] for myself
1. Given that I'm a [Party] member already participating in [Party]
1. And the [Party] I am participating is in the state of [Choosing Menu]
1. When I open the [Party Page]
1. Then the system leads me to [Choosing Menu page]
1. The system shows current situation of choosing menu (who assigned what, total bill, charge for me) and Add Menu Button
1. When I click Add Menu button
1. The system leads me to Select Menu Page
1. When I click specific menu and choose quantity by up/down button, and click Choose User button
1. The system shows pop-up window of party member list
1. When I click a member or members whom I want to assign the menu and OK button
1. The system leads me Select Menu Page
1. When I click Back button
1. The system leads me [Party Page]   
[ErrorCase] If I choose wrong menu. or just want to select another menu, I can cancel it in PartyPage(not MenuListPage). 

## Choosing Menus (modify an assigned menu)

- As a [Party] member, I want to modify an assigend [Menu] 
1. Given that I'm a party member, the party is in the state of [Choosing Menu]
2. When I open [Party Page]
3. The system shows current situation of choosing menu(who assigned what, total bill, charge for me) and Add Menu button
4. When I click specific assigned menu(even if it's assigned to other)
5. The system shows pop-up window and asks me to modify the quantity(by up/down button) or delete the assigned menu(if that menu is assigned to more than one person, the system shows extra button: 'assign free only for this user')
6. When I finish modifying the menu and click OK button
7. The system closes the pop-up

## Finishing Choosing Menu state - Party Leader

- As a Party Leader, I want to finish [Choosing Menu] state, so that the [Party] moves on to the next state

1. Given that I'm a [Party Leader]
2. And the [Party] is in the state of [Choosing Menu], and it seems that every [Party] member finished choosing menu
3. When I open [Party Page]
4. The system shows Prev state button(only for [Party Leader]), Next State button(only for [Party Leader]) and current situation of choosing menu, Add Menu button
5. When I click the Next State button
6. The system change [Party] state to [Ordering State] and update [Party Page] for corresponding state  
[ErrorCase] If I click Next State button too early, I can click prev state button to goback the page.

## After the delivery arrived

- As a [Party Leader], I want to inform to the system that the meal has arrived and designate a [User] who paid for the meal.
1. Given that I am a [Party Leader] already participating in [Party]
1. And the [Party] I am participating is in state of [Ordered]
1. When I open the [Party page]
1. Then the system shows a button that reads "Arrival Complete"
1. When I click on that button
1. Then the system shows a list of all [User]s participating in [Party]
1. When I select a [User] who paid
1. Then the system requests every [User] except the designated user to send respective amount of money

## Payment and Collection

- As a user who paid for the meal, I want to request a money retrieval.
1. Given that I am a user already participating in [Party]
1. And the Party I am participating is in state of [Payment and Collection]
1. When I open the [Party Page]
1. Then the system shows for me buttons that read "Payment Complete" to every other [User]
1. And the system shows for others the related information
1. When I click on a "Payment Complete" button of a specific [User]
1. Then the system hides the request for that [User]
1. And the system shows for me and that [User] a Payment Complete message