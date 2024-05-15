# User Stories

This page describes the functionality of babbl through the eyes of a user.

## Servers

### Join a Server

-   As a logged in user, I should be able to view all servers.
    -   When I click the "View All Servers" button, a modal pops up, and it lists all servers.
        -   If I click a server on the list, I join the server as a member.
        -   As a member on this new server, I cannot modify any channels or the server itself.

### Create a Server

-   As a logged in user, I should be able to create a new server.
    -   When I click the "Create a Server" button, a modal pops up that contains a new server form.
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