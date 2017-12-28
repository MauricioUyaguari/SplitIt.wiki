Sample State

// Models

//User Model
//Name
//Email
//image_url - default to an image
//password_digest
//session token

//Group Membership Model
// Group ID
// User ID

//Group
// Name of Group


//Bill Model
//Title
// Description
//Date
//Image
// Total Amount
//Group ID (optional)


//Split Model
//Bill ID
//User ID
//Split Due (default null)
//Amount Paid

//Comment Model
//Title
//Body
//Parent Comment ID (optional)
//Author ID
//Bill ID



```javascript
{
  entities: {

    Bills: {
      1: {
        id: 1,
        title: "Rent Bill",
        Description: "We all have to pay rent",
        Date: "December 13, 2017",
        image_url: null,
        total_amt: 45,
        group_id: null,
      },
      2: {
        id: 2,
        title: "Another Bill",
        Description: "these bills suck",
        Date: "december 23, 2017",
        image_url: null,
        total_amt: 90,
        group_id: null
      },
      3: {
        title: "Bill3",
        Description: "this bill was made for you",
        Date: "december 13, 2017",
        image_url: null,
        total_amt: 145,
        group_id: null
      }
    },


    Split Model: {
      1: {
        id: 1,
        Bill_Id: 1,
        User_Id: 23,
        Amount_Due: 20,
        Amount_Paid: 25
      },
      2: {
        id: 2,
        Bill_Id: 1,
        User_Id: 11,
        Amount_Due: 25,
        Amount_Paid: 25
      },
      3: {
        id: 3,
        Bill_Id:,
        User_Id:,
        Amount_Due:,
        Amount_Paid:
      }
    },


    Comments: {
      1: {
        id: 1,
        Title: "you still owe me remember",
        Body: "body 2",
        Parent_Comment_ID: null,
        Author_ID:  23,
        Bill_ID: 1
      },
      2: {
        id: 2,
        Title: "no I dont",
        Body: "body 3",
        Parent_Comment_ID: 1,
        Author_ID: 11,
        Bill_ID: 1,
      },
      3: {
        id: 3,
        Title: "comment 3",
        Body: "body 1"
        Parent_Comment_ID: null,
        Author_ID: 23,
        Bill_ID: 2
      }
    },


    users: {
      11: {
        id: 11,
        name: "Bob",
        email: "bob@fake.com",
        img_url: "bob_url"
      },
      23: {
        id: 23,
        name: "Jason",
        email: "jason@fake.com",
        img_url: "jason_url"
      },
      25: {
        id: 25,
        name: "Alex",
        email: "alex@fake.com"
        img_url: "alex_url"
      }
    },

      Group Membership: {
        1: {
          id: 1,
          user_id: 23,
          group_id: 1
        },

        2: {
          id: 2,
          user_id: 11,
          group_id: 1
        },

        3: {
          id: 3,
          user_id: 25,
          group_id: 1
        },
        4: {
          id: 4,
          user_id: 23,
          group_id: 2
        },
        5: {
          id: 5,
          user_id: 25,
          group_id: 2
        }
      },

      Group: {
        1: {
        id: 1
        name: "App Academy"
      },
      2: {
        id: 2,
        name: "Other bootcamp"
      }
    }

  }
  ,




  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    sessionForm: ["Session Cannot be blank"],
  },
  session: {
    id: 34,
    username: "blue_hawk",
    img_url: "some_img_url"
  }
}
