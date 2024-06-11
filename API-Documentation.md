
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
    - Body:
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
    - Body:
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

### Get All Users

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/users/`
- Description: Retrieves all users.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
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
    ]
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
    - Body:
```json
[
    {
        "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "creatorId": 1,
        "id": 1,
        "name": "General",
        "serverId": 1,
        "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT"
    },
```


### New Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/new`
- Description: Creates a new channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 14:38:39 GMT",
    "creatorId": 1,
    "id": 15,
    "name": "test channel name",
    "serverId": 1,
    "updated_at": "Tue, 11 Jun 2024 14:38:39 GMT"
}
```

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
    - Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 14:38:39 GMT",
    "creatorId": 1,
    "id": 15,
    "name": "test edited name",
    "serverId": 1,
    "updated_at": "Tue, 11 Jun 2024 14:39:39 GMT"
}
```

### Delete a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/delete`
- Description: Deletes a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body: `"Success!"`

### Join a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/join`
- Description: Joins a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body: "success"

### Leave a Channel

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/leave`
- Description: Leaves a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body: "success"

### Channel Members

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/channels/{{channelId}}/allMembers`
- Description: Retrieves all members of a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "1": {
        "created_at": "Fri, 24 May 2024 01:56:11 GMT",
        "email": "demo@aa.io",
        "id": 1,
        "imageUrl": "google.com",
        "updated_at": "Fri, 24 May 2024 01:56:11 GMT",
        "username": "Demo"
    },
    "2": {
        "created_at": "Fri, 24 May 2024 01:56:11 GMT",
        "email": "chris@aa.io",
        "id": 2,
        "imageUrl": "https://scontent-lax3-1.xx.fbcdn.net/v/t1.18169-9/29133197_1569947729793609_6420848725298898388_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=5f2048&_nc_ohc=8I6j9FKTzOgQ7kNvgEyThH-&_nc_ht=scontent-lax3-1.xx&oh=00_AYBwDhjAXxESJOtcB70ONkMtc47nm4fUYnbbK4Pz5dCkSg&oe=66765878",
        "updated_at": "Fri, 24 May 2024 01:56:11 GMT",
        "username": "Chris"
    },
    "3": {
        "created_at": "Fri, 24 May 2024 01:56:11 GMT",
        "email": "bobby@aa.io",
        "id": 3,
        "imageUrl": "google.com",
        "updated_at": "Fri, 24 May 2024 01:56:11 GMT",
        "username": "Bobby"
    }
}
```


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
    - Body:
```json
{
    "1": {
        "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "creatorId": 1,
        "description": "Lovers of Minecraft rejoice!!!",
        "id": 1,
        "imageUrl": "https://static.wikia.nocookie.net/minecraft/images/f/fe/GrassNew.png/revision/latest/scale-to-width/360?cb=20190903234415",
        "name": "MineCraft 4EVERRRRR",
        "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "users": [
            1,
            2,
            3
        ]
    },
}

```

### Get Servers by User ID

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/{{userId}}`
- Description: Retrieves all servers for a specific user.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "1": {
        "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "creatorId": 1,
        "description": "Lovers of Minecraft rejoice!!!",
        "id": 1,
        "imageUrl": "https://static.wikia.nocookie.net/minecraft/images/f/fe/GrassNew.png/revision/latest/scale-to-width/360?cb=20190903234415",
        "name": "MineCraft 4EVERRRRR",
        "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "users": [
            1,
            2,
            3
        ]
    },
}
```

### Delete Server

- Request: 
    - Method: GET
    - URL: `{{base_url}}/api/servers/{{serverId}}/delete`
- Description: Deletes a specific server.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "creatorId": 1,
    "description": "Join us for some CoD action!",
    "id": 5,
    "imageUrl": "https://yt3.googleusercontent.com/Wz_UJUsKf5PQzlWBhSf0VfshMQbahqDf6byz2uXcSEp9L5nseaCqiYWoagrYjDs3tIOVUqbYRSM=s900-c-k-c0x00ffffff-no-rj",
    "name": "Call of Duty Crew",
    "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "users": [
        1,
        2,
        3
    ]
}
```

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
    - Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 10:10:54 GMT",
    "creatorId": 1,
    "description": "create_server_test",
    "id": 6,
    "imageUrl": null,
    "name": "create_server",
    "updated_at": "Tue, 11 Jun 2024 10:10:54 GMT",
    "users": []
}
```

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
    - Body:
```json
{
    "message": "success"
}
```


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
    - Body:
```json
{
    "message": "success"
}
```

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
    - Body:
```json
{
    "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
    "creatorId": 1,
    "description": "Drop in and join the Fortnite frenzy!",
    "id": 4,
    "imageUrl": null,
    "name": "Fortnite Fanatics edit",
    "updated_at": "Tue, 11 Jun 2024 10:22:25 GMT",
    "users": [
        1,
        2,
        3
    ]
}
```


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
    - Body:
```json
[
    {
        "channelId": 1,
        "created_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "id": 1,
        "imageUrl": null,
        "isEdited": false,
        "message": "Why did the scarecrow win an award? Because he was outstanding in his field!",
        "reactions": {
            "1": {
                "emojiId": 2,
                "id": 1,
                "messageId": 1,
                "userId": 2
            },
            "6": {
                "emojiId": 1,
                "id": 6,
                "messageId": 1,
                "userId": 3
            }
        },
        "updated_at": "Tue, 11 Jun 2024 09:42:18 GMT",
        "user": {
            "imageUrl": "",
            "username": "Demo"
        },
        "userId": 1
    },
```

### New Message


- Request: 
    - Method: POST
    - URL: `{{base_url}}/api/messages/{{channelId}}/new`
- Description: Creates a new message in a specific channel.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "channelId": 1,
    "created_at": "Tue, 11 Jun 2024 14:19:44 GMT",
    "id": 71,
    "imageUrl": null,
    "isEdited": false,
    "message": "test message",
    "updated_at": "Tue, 11 Jun 2024 14:19:44 GMT",
    "userId": 1
}
```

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
    - Body:
```json
{
    "channelId": 1,
    "created_at": "Tue, 11 Jun 2024 14:19:44 GMT",
    "id": 71,
    "imageUrl": "",
    "isEdited": true,
    "message": "edited message",
    "updated_at": "Tue, 11 Jun 2024 14:24:17 GMT",
    "userId": 1
}
```

### Delete Message by ID

- Request: 
    - Method: DELETE
    - URL: `{{base_url}}/api/messages/{{messageId}}/delete`
- Description: Deletes a specific message by its ID.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body: `"Success!"`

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
    - Body:
```json
{
    "emojiId": 1,
    "id": 40,
    "messageId": 71,
    "userId": 1
}
```

### Delete Reaction

- Request: 
    - Method: DELETE
    - URL: `{{base_url}}/api/reactions/{{reactionId}}/delete`
- Description: Deletes a specific reaction.
- Response: 
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:
```json
{
    "emojiId": 1,
    "id": 40,
    "messageId": 71,
    "userId": 1
}
```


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
