```javascript
{
  entities: {
    servers: {
      1: { 
        id: 1
        name: "Gamer Chat",
        admin_id: 12,
      },
      2: {
        id: 2,
        name: "Meme-Server",
        admin_id: 1
    },
    users: {
      1: {
        id: 1,
        username: "big_bobby_22",
        owned_servers_ids: [2],
        owned_channels_ids: [12],
        friends_ids: [3, 5]
      },
      3: {
        id: 3,
        username: "ultimate_gamer",
        owned_servers_ids: [],
        owned_channels_ids: [],
        friends_ids: [1]
      }
    },
    channels: {
      12: {
      id: 12,
      name: "post-memes-here",
      admin_id: 1,
      }
    }
  },
  session: {
    currentUserId: 2
  }
  errors:  {
    login: ["Invalid credentials"],
    serverForm: ["Server name cannot be blank"]
  }
}
```