```
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "How to center a div?",
        body: "Please help me",
        user_id: 11,
      },
      2: {
        id: 2,
        title: "Why does my <p> tag look so small?",
        body: "lorem ipsum",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "How react?",
        body: "halp",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "programmer_dude25",       
      },
      25: {
        id: 25,
        username: "wwhynot",
      }
    },
    //TODO
    likes: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```