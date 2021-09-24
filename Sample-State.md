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
        comment: "__",
        commenterId: ,
        billId: 
      },
      2: {
        id: 2,
        comment: "__",
        commenterId: ,
        billId: 
 
      }
    },
    bills: {
      1: {
        id: 1,
        authorId: 1,
      },
      2: {
        id: 2,
        authorId: 3,
      }
    },
    friends: {
      1: {
        id: 1,
        userId: 1,
      },
      2: {
        id: 2,
        userId: 3,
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