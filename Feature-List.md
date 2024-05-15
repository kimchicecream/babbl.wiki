## 1. New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
  - Users not logged in will only see the landing page.
    - Dedicated buttons for sign up and log in.
    - Modal pop ups when buttons are clicked.
      - Sign up and login modals have respective forms.
* Users can use a demo log in to try the site.
  - Dedicated demo log in button on both the sign up and login modal.
  - When clicked, it signs in the user with a demo user account.
* Users can't use any messaging without logging in
  - Users not logged in will only see the landing page.
* Logged in users are directed to the main page.
  - The main page consists of a server navbar, channel navbar, a message feed, user management, and channel members list.
  - Users logged in will see a dedicated Logout button from the profile dropdown in the user management section.
* Logged out users are directed back to the landing page.

## 2. Servers
- Users are able to view all created servers.
  - When a user has no created server AND no joined servers, the main page will display two buttons to add or join servers.
- Users are able to create new servers.
  - When a user has no created server AND no joined servers, the main page will display two buttons to add or join servers.
- Users are able to update servers they created.
  - Dedicated update button on the server menu pulldown on top of the channel list.
  - Server owners can update server name, server picture, and description.
    - Modal pop up with form to update with update and cancel buttons.
- Users are able to delete servers they created.
  - Dedicated delete button on the server menu pulldown on top of the channel list.
    - Modal pop up with delete and cancel buttons.
  - Only server owner can delete their created server

## 3. Channels
- Users are able to view all channels in a server and the contents in each specific channel.
  - Users can only send messages in a channel if they've joined that channel.
  - IF Server Owner: Hovering over a channel gives options to delete/update a channel
  - IF Server Member: Hovering over a channel gives options to join (if not joined) and leave (if joined).
- Only Server Owners can create channels.
  
## 4. Messages
- Users are able to view all messages in a channel.
  - User can only view messages that are specific to that channel when selected on that channel.
- Users are able to create new messages in any channel that they join.
- When hovered over your message, dedicated delete and update buttons appear, as well as reactions button.
  - Users are able to update and delete only messages they sent.
  - Any channel member can add a reaction to any message in the channel.

## 5. Reactions
- Users are able to view all reactions on any message.
- Users are able to add reactions to any message.
  - Dedicated add reaction button appears when hovering over any message.
- Users are able to remove their reaction(s) from a message.
  - Clicking on own user's added reaction deletes the reaction.
- Users are able to add more than one reaction to any message.

## 6. BONUS: Threads
- Users should be able to view all threads within a channel.
- Users should be able to create a thread off of a message.

## 7. Bonus: Direct Messages
- Users should be able to view all direct messages between them and another user.
- Users should be able to create new direct messages.
- Users should be able to update messages they sent.
- Users should be able to delete messages they sent.