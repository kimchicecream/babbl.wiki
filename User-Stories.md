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