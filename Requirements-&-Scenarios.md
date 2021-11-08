## Signup & Login

* A user signs up for the platform by entering following information:
  * e-mail address
  * password
  * name, surname
  * interests (what do you want to learn/do? What you can offer?)
  * location (city, optional)
  * picture (optional)
  * phone number (optional)
  * about (what are you good at? What do you do? What is your occupation?)

* A user (if already signed up) can sign in with following information:
  * e-mail
  * password

## Search

* A user searches for offerings with keywords reflecting the interest area of the desired offerings.
* A user searches for other users with keywords for interest areas and/or name, surname.
* A user searches for events with keywords for interest areas and/or event name.
* A user filters the search results according to following criteria:
  * status of the offering/event (open/completed/cancelled)
  * the city offerings/events take place
  * instructor of the offering
  * date of the offering

## Offering

* A user displays offering details with following information:
  * name
  * interest areas (keywords)
  * the status (open/completed/cancelled)
  * instructor
  * list and number of participants
  * duration
  * date
  * address
  * average rating (only if the event is completed)
* A user sends a request to register for an offering to the instructor. 
* The instructor sees the profile of the users who sent a request to register to offering.
* The instructor approves the user's request to register for the offering.
* The instructor denies the user's request to register for the offering (may be due to capacity of the offering or other reasons).
* The user sees if the instructor approved or denied the request.
* The user withdraws the request even if it has been approved.
* An instructor creates an offering with following information:
  * offering name
  * interest areas (keywords)
  * the status (open is automatically selected and cannot be changed)
  * instructor (the user's name is automatically written and cannot be changed)
  * duration
  * date
  * address
* An instructor cancels the offering until the end of the offering session. 
* If the offering is not cancelled and the user hasn't withdrawn, then the offering is accepted to have taken place.
* Offerings are rated only by the users who participated.

## Recommendation

* A user recommends a certain offering to take place.
* When recommending an offering, a user specifies the content and venue (city) of the offering.
* All users access the recommendations.
* A user can see who recommended an offering so that they can communicate for further details if necessary.

## Events

* Events differ from offerings.
* Events do not require any credits to join.
* Events do not have instructors and hence nobody collects coins for creating an event.
* An event is created by any user with following information: 
  * event name
  * interest areas (keywords)
  * the status (open is automatically selected and cannot be changed)
  * duration
  * date
  * address
  * recommended capacity
  * number of registered users
* A user registers for an event without any approval needed.
* A user withdraws from an event.
* A user who created the event cancels it until the end of the event session.
* Events are rated only by the users who participated.
* No registrations more than the capacity can be made

## Profile

* Information acquired when signing up is used in the profile.
* A profile of a user has following information:
  * name (given name & surname)
  * e-mail
  * phone number
  * interests
  * about
  * credit balance (only visible to the account holder)
  * average ratings from the offerings hosted
  * past attended offerings/events
  * upcoming registered offerings/events
* A user is not allowed to edit the following profile information:
  * credit balance (only visible to the account holder)
  * average ratings from the offerings hosted
  * past attended offerings/events
  * upcoming registered offerings/events (only if the user withdraws from the offering/event)
* A user can open other users profile and follow/unfollow them.
* To follow users it is not required to have them follow you back.
* To follow users there are no additional confirmation mechanism.

## Browse

* The offerings/events created by the people followed are displayed along with following information:
  * name
  * content (interest keywords)
  * date
  * venue
  * pictures (optional)
  * rating (if available)
* The offerings/events are displayed in ascending order with respect to the offering/event date.

## Interests

* As a user types an interest, the system make recommendations based on previously saved interests.
* The user selects interests among the recommendations.
* A user creates a new interest area and adds it to his/her interest list.
* Once a user creates a new interest, the system adds this interest to the interest pool.
* Once an interest is added to the pool, it is recommended in the next interest typings along with other interest areas.

## Inappropriate Content Complaints

* If a user encounters a content (offering, event, profile), the user complains about this content by sending out following information:
  * Name (offering, event, profile)
  * About (where inappropriate content is explained)
* The inappropriate content is reviewed by the editors of the platform and is removed if necessary.

## Economy

* The economy is based on hour credit.
* Each user earns 5 hours credit when signed up.
* For each hour of offering the user attended, 1 hour credit is spent.
* For each hour of offering the user hosted (instructed), 1 hour credit is deposited (independent from the participant number).
* The credits that will be required for the upcoming offerings will be withdrawn from the user's balance on the registration. Once the registration is cancelled it will be deposited back to the account. So, the user will not be able to register events that will require more credits than the user has.
* The credits that will be added to the user's balance for the upcoming hosted offerings will be deposited to the user's balance once the offering is completed. 

## Classes and Functions

<img width="1434" alt="image" src="https://user-images.githubusercontent.com/62806402/140529334-1c66df77-2576-4f5e-82de-7399576dccaa.png">

## Sequence Diagrams

<img width="746" alt="Screen Shot 2021-11-08 at 6 02 21 PM" src="https://user-images.githubusercontent.com/62806402/140765752-45273bfc-a24f-48ac-89d6-f5d82336b391.png">
<img width="746" alt="Screen Shot 2021-11-08 at 6 01 18 PM" src="https://user-images.githubusercontent.com/62806402/140766060-d2bd5f63-b76a-4a0b-8774-d7b54c91ea10.png">
<img width="746" alt="Screen Shot 2021-11-08 at 6 01 10 PM" src="https://user-images.githubusercontent.com/62806402/140766166-9afe8db8-62a2-4982-abcf-4327a17916ea.png">

## Concrete Scenarios

### Scenario 1

* Kaan loves to play tennis and has been looking for activities to train and develop his skills.
* He was browsing in internet to find social platforms where he can engage in tennis activities with other players.
* He came across our platform and wanted to give it a shot.
* Firstly, he signs up to the platform by filling in a form with following information:
  * e-mail address: kaan@abc.com
  * password: 123456
  * name, surname: Kaan Kaya
  * interests: Tennis, Sports, Outdoor Activities, Guitar
  * location: Istanbul
  * phone number: (111) 111 11 11
  * about: I am 30 years old and I am a master's student in Software Engineering at Bogazici University. I am very good at playing Guitar and I am the Guitarist of the band called "Talentist".
* On the search page, he types the keyword "Tennis" and makes a search.
* He sees the following headers: 
  * Offerings
  * Events
  * Users
* He sees bunch of tennis offerings but hasn't seen any taking place in Istanbul.
* Then he decided to filter the search results and opened the filter page. 
* On the filter page, in the city area, he picks Istanbul and submits his search.
* After he filtered the results, he saw that no matching results appeared.
* Although there are no matching results, he still wanted to participate a tennis offering in Istanbul. So, he made a recommendation with the city Istanbul and content "Tennis" and waits for a user to show up and create a related offering as an instructor.

### Scenario 2

* Arda is born and raised in Paris and was a chef in a famous French restaurant. 
* This year he moved to Istanbul and started working at Eataly as a chef.
* He already has an account at our platform.
* He signs in with following information:
  * e-mail
  * password
* He opens his profile page and clicks the button "Create Offering".
* A form appears and he fills in the form with following information:
  * offering name: Cooking Paris Steak
  * interest areas: cooking, culinary arts, steak, French steak, food, French food, chef, dinner, meat
  * the status (open is automatically selected and cannot be changed)
  * instructor (the user's name is automatically written and cannot be changed)
  * duration: 3 hours
  * date: 13/12/2021, 01:00 PM
  * address: online (link will be shared later)
* After creating the offering now he waits for others to send request to join the offering. 

## Sketches

![sign up](https://user-images.githubusercontent.com/62806402/140525824-fbe2b116-3dd8-40c3-b248-c2fdbf35505b.png)
![search](https://user-images.githubusercontent.com/62806402/140525851-9646600b-abeb-4ccb-b73a-0f46b3b1ddd3.png)
![recommendation](https://user-images.githubusercontent.com/62806402/140525873-41cb32f7-c820-4633-9791-41dd38851218.png)
![create event](https://user-images.githubusercontent.com/62806402/140525885-8f00c223-36bc-4c1e-bb50-e9e176c68c36.png)

