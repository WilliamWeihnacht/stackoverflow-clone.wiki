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
        title: "Lorem ipsum",
        body: "dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "How react?",
        body: "halp",
        authorId: 11,
      }
    },
    answers: {
      1: {
        id: 1,
          user_id: 25,
          body: "Yes",
        question_id: 3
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
    question_votes: {
      1: {
       id: 1, 
         userId: 11,
         question_id: 1,
         upvote: true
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