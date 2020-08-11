
```js
{
  entities: {
    servers: {
      1: {
        id: 1,
        server_name: "Los Angeles Lakers",
        owner_id: 23,
      },
      2: {
        id: 2,
        server_name: "Toronto Raptors",
        owner_id: 7,
      },
      3: {
        id: 3,
        server_name: "Golden State Warriors",
        owner_id: 30,
      }
    },
    users: {
      23: {
        id: 23,
        username: "LebronJames",
        servers: [1, 2],
        channels: [1],       
      },
      7: {
        id: 7,
        username: "KyleLowry",
        servers: [2],
        channels: [1, 2, 3],  
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    username: ["Username already taken"],
    email: ["Email already in use"],
  },
  session: { currentUserId: 35 }
}
```