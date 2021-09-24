```js
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Danny",
        email: "danny@split.com",
      },
      2: {
        id: 2,
        name: "Grace",
        email: "grace@split.com",
      },
      3: {
        id: 3,
        name: "Haru",
        email: "haru@split.com",
      },
      4: {
        id: 4,
        name: "Pepper",
        email: "pepper@split.com",
      },

    },
    comments: {
      1: {
        id: 1,
        comment: "Thanks for the early payment",
        commenter_id: 1,
        bill_id: 2 
      },
      2: {
        id: 2,
        comment: "You're welcome",
        commenter_id: 2,
        bill_id: 2 
 
      }
    },
    bills: {
      1: {
        id: 1,
        author_id: 1,
      },
      2: {
        id: 2,
        author_id: 3,
      }
    },
    friends: {
      1: {
        id: 1,
        user_id: 1,
      },
      2: {
        id: 2,
        user_id: 3,
      }
    },
  },
  session: {
    currentUser: 1}
  ui: {
    loading: true/false,
    modalOpen: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    __Form: ["__ body cannot be blank"],
  },
}