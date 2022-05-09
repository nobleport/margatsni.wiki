```js
{
  entities: {
    pics: {
      1: {
        id: 1,
        caption: "Text here",
        authorId: 8,
      },
      2: {
        id: 2,
        body: "Text here",
        authorId: 15,
      },
      3: {
        id: 3,
        body: "Text here",
        authorId: 17,
      }
    },
    users: {
      11: {
        id: 11,
        username: "username here",       
      },
      25: {
        id: 25,
        username: "username here"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           picId: 1
        }
    }
    comments: {
        1: {
           id: 1,
           body: "comment text here",
           authorId: 2,
           picId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    picForm: ["Caption body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```