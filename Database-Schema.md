# Database Schema
This database models Babbl's core functionalities. It consists of several tables that represent **users**, **servers**, **channels**, **messages**, **reactions**, and **server/channel memberships**.

![Database Schema Image](https://i.postimg.cc/Nj21tCxj/database-schema.png)

## Users Table
```
Table Users {
  id int [primary key]
  firstName varchar
  lastName varchar
  email varchar
  username varchar
  hashedPassword varchar
}
```
The Users table stores user information such as their names, email addresses, and usernames, along with a hashed password for authentication. Each user has a unique identifier ('id') as the primary key.

## Servers Table
```
Table Servers {
  id int [primary key]
  name varchar
  creatorId int
}
```
The servers table stores the name of the server and a unique creatorId that traces back to the userId who made the server. Each server has a unique identifier ('id') as the primary key.

Table Channels {
  id int [primary key]
  name varchar
  serverId int
  creatorId int
}

Table Messages {
  id int [primary key]
  userId int
  channelId int
}

Table Reactions {
  id int [primary key]
  messageId int
  userId int
}

Table ServerMembership {
  id int [primary key]
  userId int
  serverId int
}

Table ChannelMembership {
  id int [primary key]
  userId int
  channelId int
}

Ref: Users.id < ServerMembership.userId
Ref: Users.id < ChannelMembership.userId
Ref: Users.id < Reactions.userId
Ref: Users.id < Messages.userId
Ref: Servers.id < ServerMembership.serverId
Ref: Servers.id < Channels.serverId
Ref: Channels.id < ChannelMembership.channelId
Ref: Channels.id < Messages.channelId
Ref: Messages.id < Reactions.messageId