```js
{
  entities: {
    users: {
      88: {
        id: 88,
        firstName: "Edward",
        lastName: "Scissorhands", 
        email: "edwardhands@hasmany.com
      },
      28: {
        id: 28,
        firstName: "David",
        lastName: "McCoolio",
        email: "macduper@superduper.com"
      }
    },
    stories: {
      1: {
        id: 1,
        title: "My First Story",
        body: "But if you had regular hands.. you'd be like everybody else!",
        authorId: 88,
      },
      2: {
        id: 2,
        title: "My Second Story", 
        body: "You have 20 seconds MacDuper",
        authorId: 28,
      },
      3: {
        id: 3,
        body: "My first story!",
        authorId: 1,
      }
    },
    applauds: {
        1: {
           id: 1, 
           userId: 28,
           storyId: 1
        },
        2: {
           id: 2, 
           userId: 88,
           storyId: 2
        }
    },
    responses: {
        1: {
           id: 1, 
           userId: 28,
           storyId: 1,
           body: "Great story!"
        },
        2: {
           id: 2, 
           userId: 88,
           storyId: 2,
           body: "Love this!" 
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid email and/or password!"],
    responseForm: ["Cannot have an empty response!"],
  },
  session: { currentUserId: 88 }
}
```