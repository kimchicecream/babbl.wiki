This database models Babbl's core functionalities. It consists of several tables that represent **users**, **servers**, **channels**, **messages**, **reactions**, and **server/channel memberships**.

![Database Schema Image](https://i.postimg.cc/vH5btnCy/database-schema.png)

## Users Table
```
Table Users {
  id int [primary key]
  firstName varchar
  lastName varchar
  email varchar
  username varchar
  hashedPassword varchar
  imageUrl varchar
}
```
The Users table stores user information such as their names, email addresses, and usernames, profile pictures ('imageUrl'), along with a hashed password for authentication. Each user has a unique identifier ('id') as the primary key.

## Servers Table
```
Table Servers {
  id int [primary key]
  name varchar
  creatorId int
  description varchar(2000)
  imageUrl varchar
}
```
The Servers table stores the name of the server, server picture ('imageUrl'), and a unique creatorId that traces back to the userId who made the server. Each server has a unique identifier ('id') as the primary key. The creatorId references a one to many relationship to the Users table id.

## Channels Table
```
Table Channels {
  id int [primary key]
  name varchar
  serverId int
  creatorId int
}
```
The channels are specific to servers and are stored in the Channels table, which includes the name of the channel and references to both the server it belongs to ('serverId') and the user who created it ('creatorId'). Each channel has a unique identifier ('id') as the primary key.

## Messages Table
```
Table Messages {
  id int [primary key]
  userId int
  channelId int
  message varchar
  imageUrl varchar
  isEdited boolean
}
```
Messages are sent within channels are stored in the Messages table, which include a reference to the user who sent the message ('userId') and the channel it was sent in ('channelId'). It also includes a imageUrl column that implements a feature to send pictures are messages.

## Reactions Table
```
Table Reactions {
  id int [primary key]
  messageId int
  userId int
  emojiId int
}
```
User reactions to messages are stored in the Reactions table, which includes an emoji that stores a reaction and references to both the message being reacted to ('messageId') and the user who reacted ('userId').

## Server Membership Table
```
Table ServerMembership {
  id int [primary key]
  userId int
  serverId int
}
```
User memberships to servers are stored in the ServerMembership table. It references the user ('userId') and the server they are a part of ('serverId').

## Channel Membership Table
```
Table ChannelMembership {
  id int [primary key]
  userId int
  channelId int
}
```
User memberships to channels are stored in the ChannelMembership table. It references the user ('userId') and the channel they are a part of ('channelId').

--- 
### Structure of the babbl Redux Store



![Drawing 2024-05-27 21 28 06 excalidraw](https://github.com/kimchicecream/babbl/assets/52815066/40776ee9-9cc6-410e-a79b-f8afd5374cfc)

