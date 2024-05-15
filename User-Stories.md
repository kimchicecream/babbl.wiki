# User Stories

This page describes the functionality of babbl through the eyes of a user.

## Users

### Sign Up

* As an unregistered and unauthorized user, I should be able to sign up for the website by clicking the "Sign Up" button.
  * When I click the "Sign Up" button, a modal appears that contains the signup form
    * The form has fields for my email, username, first name, last name, password, and profile image upload. Below is a "Submit" button.
    * The submit button should redirect the user to the main page (if form validations pass).
  * When I enter invalid data on the sign-up form:
    * The website should inform me of the validations I failed to pass.
    * I can try again without needing to refill forms I entered valid data into.

### Log in

* As an unregistered and unauthorized user, I should be able to log in by clicking the "Log in" button.
  * When I click the "Log in" button, a modal appears that contains the log in form.
    * The log in form has the fields email/username and password. Below is a "Log In" button.
    * The log in button should redirect the user to the main page (if form validations pass).
  * When I enter invalid data on the log-in form:
    * The website should inform me of the validations I failed to pass.
    * I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I should be able to sign in as a demo user.
  * When I'm on the landing page, I should see a "Demo User Log In" button below the "Sign Up" and "Log In".
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I should be able to log out from the User Management dropdown menu.
  * On the dropdown menu, there is a "Log Out" button.
     * When clicked, the user is logged out and redirected to the landing page.

## Servers

### Join a Server

-   As a logged in user, I should be able to view all servers.
-   If I log in and belong to no servers, a modal appears, directing me to choose one of the following servers in order to continue using the app.
    -   If I hover over a server on the list, a tooltip appears that says "Join [title of server]".
    -   If I click a server on the list, I join the server as a member.
    -   As a member on this new server, I cannot modify any channels or the server itself.

### Create a Server

-   As a logged in user, I should be able to create a new server.
    -   When I click the "Create a Server" button, a modal appears that contains a new server form.
        -   The form has the fields name, description, and imageUrl.
        -   The submit button on the bottom says "Create Server"
        -   If I don't fill out these fields properly, I get validation errors specifying the issue on each field
            -   When I fill out these fields properly and click "Create Server", the modal closes and I am redirected to my newly created server.

### Updating a Server

-   As the user who created a server, I should be able to modify the name, description, and image of the server.
-   If I click on the server menu button, a modal pops up.
    -   In the modal, there is an "Edit Server" button and a "Delete Server" button.
    -   If I click the "Edit Server" button, the menu modal closes, and a new modal appears that contains an edit server form.
        -   This form is identical to the new server modal, but the confirm button says "Edit Server"
    -   If I don't fill out each field properly, I get validation errors specifying the issue on each field.
        -   When I fill out these fields properly and click "Edit Server", the modal closes and I am redirected to the standard server view my now-modified server.

### Deleting a Server

-   As the user who created a server, if I click on the server menu button, a modal pops up
    -   In the modal, there is an "Edit Server" button and a "Delete Server" button.
    -   If I click "Delete Server", the modal doesn't close, and a new modal appears in the middle of the window asking if I am sure if I want to delete the server.
        -   If I click the confirm button in the new modal, the modals close and I am redirected to the home page.



## Messages
### Viewing Messages in a Channel
- As a logged-in user in a channel I joined, I want to be able to view all messages in the channel so that I can follow discussions and interact with other members.
  -	I should be able to scroll through the history of messages in the channel.
  -	Messages should show the time of posting and the username of the sender.
  -	New messages should appear in real-time without needing to refresh the page.

### Creating New Messages
- As a logged-in user in a channel I joined, I want to be able to post new messages in the channel so that I can engage in ongoing discussions and share my thoughts.
  -	On the channel page, there should be a text input box where I can type my message.
  -	I should have the option to send the message by clicking a "Send" button/icon.
  -	After sending, the message should appear in the channel's message list without needing to refresh the page.

### Updating Messages
- As a logged-in user in a channel I joined, I want to be able to edit messages I have sent so that I can correct errors or update information.
  -	Next to each message I have sent, there should be an "Edit" option.
  -	Clicking "Edit" should replace the message with a text input containing the current message content, allowing me to make modifications.
  -	I should be able to submit the updated message by clicking a "Send" button/icon.
  -	The updated message should immediately reflect in the channel, and there should be an indication ("edited") that the message has been modified.

### Deleting Messages
- As a logged-in user in a channel I joined, I want to be able to delete messages I have sent.
  -	Next to each message I have sent, there should be a "Delete" option.
  -	Clicking "Delete" should prompt a confirmation modal asking if I am sure I want to delete the message.
  -	Upon confirming, the message should be removed from the channel immediately without refreshing.

## Reactions
Reactions can only exist on messages.
### Reacting to a message
- As a logged-in user in a channel where I can send my own and view other's messages, I can react (or add an emoji) to any of the messages in that channel, as well as any other channel on any other server.
  - All messages have a default grayed-out 'reaction icon' button. This button comes into view when hovered over a specific message. When pressed/clicked, a reaction selection modal pops up for me to choose a reaction to attach onto that specific message.
  - After clicking a reaction from the reaction selection modal, the modal disappears and a reaction takes the place of the default grayed-out 'reaction icon' button. My added reaction is still a button that when hovered over, is highlighted. The highlight indicates that it can be pressed again. What happens when I press it again?

### Removing a reaction from a message
- Removing a reaction is as simple _clicking again_ on my added reaction. The reaction is essentially a button that gets highlighted when hovered over. 
- I cannot remove a reaction that I did not make.

### Adding more reactions
- I want to express myself a bit more to a cheerful message. I already reacted to that cheerful message with a smiley face, but want to add another 'thumbs up' icon. When I hover over my smiley face reaction, another button comes into view right next to that smiley face reaction. When I pressed on that button, it opens up a reaction selection modal for me to add more reactions.
  - After clicking a reaction, the reaction selection modal disappears and now I see two reactions on a single message. They are both dedicated buttons to that reaction icon so anyone else can add onto it.

### Reaction count
- I sent a cheerful message to a channel and another user reacted with a heart reaction. The message got a lot of attention and many others gave heart reactions to my cheerful message.
  - As people gave the same heart reaction to my message, a number showed up in that reaction button. When it was just a single heart reaction, there were no numbers displayed in the reaction button. I can safely assume that when at least 2 other users react with the same reaction icon, the count for it displays in the reaction button.

