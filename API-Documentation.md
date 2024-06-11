
## USER AUTHENTICATION/AUTHORIZATION

[](https://github.com/kimchicecream/babbl/wiki/API-Documentation#user-authenticationauthorization)

### All endpoints that require authentication

[](https://github.com/kimchicecream/babbl/wiki/API-Documentation#all-endpoints-that-require-authentication)

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication
    - Status Code: 401
    - Headers:
        - Content-Type: application/json
    - Body:
        
        ```json
        {
           "message": "Authentication required"
        }
        ```
        

### All endpoints that require proper authorization

[](https://github.com/kimchicecream/babbl/wiki/API-Documentation#all-endpoints-that-require-proper-authorization)

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization
    - Status Code: 403
    - Headers:
        - Content-Type: application/json
    - Body:
        
        ```json
        {
           "message": "Forbidden"
        }
        ```


## USER ROUTES
----

### Authenticate

### Sign Up

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/auth/signup`
    - Body: form-data
- Description: Creates a new user and logs them in.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
-body
```json
{
    "created_at": "Tue, 11 Jun 2024 09:59:07 GMT",
    "email": "test1@aa.io",
    "id": 6,
    "imageUrl": null,
    "updated_at": "Tue, 11 Jun 2024 09:59:07 GMT",
    "username": "Tester"
}

```

### Login

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/auth/login`
    - Body: form-data
- Description: Logs in a user.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
- Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "email": "demo@aa.io",
    "id": 1,
    "imageUrl": "",
    "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "username": "Demo"
}
```


### Logout

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/auth/logout`
- Description: Logs a user out.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
-body
```json
{
    "message": "User logged out"
}
```


### Get User by ID

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/users/{{id}}`
- Description: Retrieves a user by ID.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
-body
```json
{
    "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "email": "demo@aa.io",
    "id": 1,
    "imageUrl": "",
    "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "username": "Demo"
}
```

### Get All Users

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/users/`
- Description: Retrieves all users.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
-body:
```json
{
    "users": [
        {
            "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
            "email": "demo@aa.io",
            "id": 1,
            "imageUrl": "",
            "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
            "username": "Demo"
        },
....]
}
```

## CHANNEL ROUTES
---

### Get All Channels in a Server

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{serversId}}/all`
- Description: Retrieves all channels in a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json


### New Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/new`
- Description: Creates a new channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Delete a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/delete`
- Description: Deletes a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Edit Channel

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/channels/{{channelId}}/edit`
    - Body: form-data
- Description: Edits a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Join a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/join`
- Description: Joins a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Leave a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/leave`
- Description: Leaves a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Channel Members

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/allMembers`
- Description: Retrieves all members of a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json


## SERVER ROUTES
---

### Get All Servers

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/all`
- Description: Retrieves all servers.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Get Servers by User ID

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/{{userId}}`
- Description: Retrieves all servers for a specific user.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Delete Server

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/{{serverId}}/delete`
- Description: Deletes a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Create New Server

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/servers/create`
    - Body: form-data
- Description: Creates a new server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
### Join Server

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/servers/{{serverId}}/join`
    - Body: form-data
- Description: Joins a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Leave Server

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/servers/{{serverId}}/leave`
    - Body: form-data
- Description: Leaves a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Edit Server

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/servers/{{serverId}}/edit`
    - Body: form-data
- Description: Edits a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json


## MESSAGE ROUTES
---

### All Messages by Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/messages/{{channelsId}}`
- Description: Retrieves all messages in a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### New Message

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/messages/{{channelId}}/new`
- Description: Creates a new message in a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Delete Message by ID

- Request: 
    - Method: DELETE
    - URL: `{{base_url}}/api/messages/{{messageId}}/delete`
- Description: Deletes a specific message by its ID.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Delete Reaction

- Request: 
    - Method: DELETE
    - URL: `{{base_url}}/api/reactions/{{reactionId}}/delete`
- Description: Deletes a specific reaction.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Edit Message by ID

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/messages/{{messageId}}/edit`
    - Body: form-data
- Description: Edits a specific message by its ID.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Add Reaction

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/messages/{{messageId}}/reactions`
    - Body: form-data
- Description: Adds a reaction to a specific message.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json


## MISCELLANEOUS
---
### Help

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/docs`
- Description: Returns all API routes and their doc strings.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
