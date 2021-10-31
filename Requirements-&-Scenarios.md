# Scope

* The social platform that will satisfy the project requirements should be a website.
* The website should enable users to:
  * sign up to the platform
  * sign in to the platform
  * search for offerings
  * visit an offering page
  * create a profile page
  * register for offerings
  * create offerings
  * follow/unfollow other users
  * surf on a feed page

## Signing Up

* A user can sign up for the platform by entering following information:
  * e-mail address
  * password
  * name, surname
  * interests (what are you good at, what do you want to learn/do? What you can offer?)
  * location (city, optional)
  * picture (optional)
  * phone number (optional)

## Signing In

* A user (if already signed up) can sign in with following information:
  * e-mail
  * password

## Offering Search

* In the main page a search bar appears where users type offering names (if known) or keywords for the type of offerings they are looking for.
* Each offering has a list of keywords which reflect the content and interest areas of the offerings. What the search page does, is comparing and matching the keywords given by the users with the keywords saved for the offerings, so that users find list of offerings related to their search.
* Offerings and users are listed separately under different headers on the same search page. Offerings list is under the Offerings header.
* Once the list is shown to users, a filter page is accessible through a filter icon.
* On the filter page, the users can filter the list with respect to the status of the offering (open/completed/cancelled), the city the events take place, the instructor and the date of the offering.
* When clicked on an offering listed on the search page, the event's page opens.

## Offering Page

* The offering page is the main page of the event.
* On this page, the following information is shown to the user:
  * name
  * interest areas (keywords)
  * the status (open/completed/cancelled)
  * instructor
  * list and number of participants
  * duration
  * date
  * address
  * average rating (only if the event is completed)

## Profile Page

* The profile page is the main page for a user to display personal information.
* On this page, the following information can be displayed:
  * name
  * phone number
  * interests
  * credit balance (only visible to the account holder)
  * average ratings from the events hosted
  * past attended events
  * upcoming registered events

## Offering Registration

* Offering registration is made on the Offering main page.
* To register to an Offering, the user clicks on the "Register" button, so the user is added to the participant list for the Offering.
* If registered to an Offering, instead of a register button, there is a "Cancel Registration" button. If clicked, the user is removed from the participation list.

## Creating Offering

* Creating offering is made on the profile page.
* To create an offer, the user clicks to "Create Offering" button.
* When clicked on the create offering button, a form is prompted to the user where the following fields should be filled and submitted:
  * offering name
  * interest areas (keywords)
  * the status (open is automatically selected and cannot be changed)
  * instructor (the user's name is automatically written and cannot be changed)
  * duration
  * date
  * address
* If there are any empty fields on the form and the user clicks the submit button at the bottom of the form, an error is prompted indicating that none of the fields can be empty.
* Once the format check is passed, the event is created and can be list on the search page.
* The user is prompted a confirmation message on the screen.

## Following Users

* To find a user, the name or interest area is typed in the search bar (the same search bar as in the event search). Events and users are listed separately under different headers. 
* When clicked on a user on the list under the Users header, the user's profile page is opened.
* On the user's profile page "Follow" and "Unfollow" buttons are displayed (follow if not following, unfollow if following)
* If follow is clicked, the user is added to the following list.
* If unfollow is clicked, the user is removed from the following list.
* In order to follow an account, there is no need to be followed back.

## Feed Page

* The feed page is where the events created by the people followed are displayed.
* The events are displayed in ascending order with respect to the event date.

# Economy

* The economy is based on hour credit.
* Each user earns 5 hours credit when signed up.
* For each hour of event the user attended, 1 hour credit is spent.
* For each hour of event the user hosted (instructed), 1 hour credit is deposited (independent from the participant number).

# Scenarios

* A user can search other users by name or by interest areas and get a list of matching results so that the user can follow and look at the events other users create. 
* A user can search events by name or interest areas and get a list of matching results so that user can register to an event of interest.

# Classes and Functions

<img width="1459" alt="image" src="https://user-images.githubusercontent.com/62806402/138883251-8ab743a9-d83b-40fc-99b1-2af2daf730d0.png">
