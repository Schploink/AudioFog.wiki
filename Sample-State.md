```js
{
  entities: {
    sounds: {
      1: {
        id: 1,
        description: "my cousins dog made a mixtape",
        uploader_id: 12,
      },
      2: {
        id: 2,
        description: "my cousins best friends moms dog made a mixtape",
        uploader_id: 15,
      },
      3: {
        id: 3,
        description: "my mixtape",
        uploader_id: 12,
      }
    },
    users: {
      11: {
        id: 12,
        username: "schploink",       
      },
      25: {
        id: 15,
        username: "actual_garbage",
     }
    },
    comments: {
      1: {
        id: 1,
        user_id: 12,
        sound_id: 1,
        comment_text: "good dog",
      }
      },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 15 }
}
```