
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


## API, ALL ROUTES

### All Messages by Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/messages/{{channelsId}}`
- Description: Retrieves all messages in a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Get All Servers

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/all`
- Description: Retrieves all servers.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Authenticate

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/auth/`
- Description: Authenticates a user.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Get All Channels in a Server

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{serversId}}/all`
- Description: Retrieves all channels in a specific server.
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

### Help

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/docs`
- Description: Returns all API routes and their doc strings.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Logout

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/auth/logout`
- Description: Logs a user out.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### New Message

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/messages/{{channelId}}/new`
- Description: Creates a new message in a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Delete Message by ID

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/messages/{{messageId}}/delete`
- Description: Deletes a specific message by its ID.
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

### Delete Reaction

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/reactions/{{reactionId}}/delete`
- Description: Deletes a specific reaction.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json

### Root Directory

- Request: 
    - Method: GET
    - URL: `{{base_url}}/`
- Description: Directs to the public directory in production environment for favicon or index.html requests.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: text/html

### Specific Path in Root Directory

- Request: 
    - Method: GET
    - URL: `{{base_url}}/{{path}}`
- Description: Directs to a specific path in the public directory in production environment for favicon or index.html requests.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: text/html

### Delete Server

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/{{serverId}}/delete`
- Description: Deletes a specific server.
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

### Unauthorized

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/auth/unauthorized`
- Description: Returns unauthorized JSON when flask-login authentication fails.
- Response: 
    - Status Code: 401
    - Headers:
        - Content-Type: application/json
    - Body:
        
        ```json
        {
           "message": "Authentication required"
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

### Get All Users

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/users/`
- Description: Retrieves all users.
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

### New Message (POST)

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/messages/{{channelId}}/new`
    - Body: form-data
- Description: Creates a new message in a specific channel.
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

### Create New Channel

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/channels/new`
    - Body: form-data
- Description: Creates a new channel.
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

### Sign Up

- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/auth/signup`
    - Body: form-data
- Description: Creates a new user and logs them in.
- Response: 
    - Status Code: 201
    - Headers:
        - Content-Type: application/json