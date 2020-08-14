## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

+ `/feed`
  + `ServerIndex`
    + `ServerIndexItem`
  + `FriendsIndex`
    + `FriendsIndexItem`
    + `MessagesIndex`
      + `MessagesIndexItem`

+ `/users/:userId`
  + `ProfileComponent`

+ `/server/new`
  + `ServerForm`
+ `/servers/:serverId`
  + `ServerShow`
+ `/servers/:serverId/edit`
  + `ServerForm`

+ `/channel/new`
  + `ChannelForm`
+ `/channel/:channelId`
  + `ChannelShow`
+ `/channels/:channelId/edit`
  + `ChannelForm`

+ `/friend/new`
  + `FriendForm`
+ `/friend/:friendId`
  + `FriendShow`
+ `/friends/:friendId/edit`
  + `FriendForm`