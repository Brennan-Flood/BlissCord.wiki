Component Structure:
  * `Root`
    * `App`
      * (main component)
      * `Footer` (user info)
***
The following routes will pertain to the main component ('root')
  * `/`
    * `Splash`
  * `/login`
    * `SessionForm`
  * `/signup`
    * `SessionForm`
  * `/explore`
    * `ServerIndex`
  * `/servers/:serverId`
    * `ServerShow`
    * `ChannelIndex`
      * `ChannelIndexItem`
  * `/servers/new`
    * `ServerForm`
  * `/servers/:serverId/edit`
    * `ServerForm`
  * `/servers/:serverId/channels/:channelId`
    * `ChannelShow
  * `/servers/:serverId/channels/new`
    * `ChannelForm`
  * `/friends/:userId`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `FriendRequestForm`
  
 
 
