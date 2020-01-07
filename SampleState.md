    {
      entities: {
      tasks:{
        1: {
          id: 1,
          body: "something",
          taskerId: 1,
         },

         2: {
          id: 2,
          body: "something else",
          taskerId: 2,
            },
        }, 
       users: {
         1: {
        id: 1,
        username: "beepboo",
        createdtasks: [1, 2, 3]
         },

         2: {
        id: 2,
        username: "taco",
        createdtasks: [4, 5, 6]
         }
       },      
     }
     ui: {
       loading: true/false
     },
      errors: {
       login: ["Incorrect Credentials: wrong username/password"],
       taskForm: ["cannot be blank"],
      },
      session: { currentUserId: 1 }
    }
