
```javascript
entities: {
  users: {
    1: {
      email: "abc@gmail.com",
      image_url: some_url_here
      BillstoPay = [1, 2 ,3]
      PaymentsMade = [ 3, 4, 6 ,8],
      authoredComments = [4, 2, 3 4]
    },
    2: {
      email: "segundo@gmail.com",
      image_url: some_url_here
      BillstoPay = [1, 2 ,3]
      PaymentsMade = [ 3, 4, 6 ,8],
      authoredComments = [4, 2, 3 4]

    },
    3: {
      email: "tres@gmail.com",
      image_url: some_url_here
      BillstoPay = [1, 2 ,3]
      PaymentsMade = [ 3, 4, 6 ,8],
      authoredComments = [4, 2, 3 4]
    }
  },

  bills: {
    1: {
      title: "1st Bill",
      Description: "this is the first Description",
      Date: 01/03/2018,
      image_url: some_url
      total_amt: 45.45,
      users_to_pay = [1, 2, 3],
      transactions_id = [1, 2],
      comments: []
    },
    2: {
      title: "2nd Bill",
      Description: "this is the second Description",
      Date: 01/03/2018,
      image_url: some_url
      total_amt: 90.45,
      users_to_pay = [1, 2],
      transactions_id = [3],
      comments = [1,2]
    },

    3: {
      title: "3rd Bill",
      Description: "third Description",
      Date: 01/05/2018,
      image_url: some_url
      total_amt: 105.45,
      users_to_pay = [1, 3],
      transactions_id = [4],
      comments = [3]
    }
  },




  split: {
    1: {
      user_id: 1,
      bill_id: 1,
      amount_due: 45.45,
      transactions_id: [1,2]
    },
    2: {
      user_id: 1,
      bill_id: 2,
      amount_due: 45.45,
      transactions_id: [3]
    },
    3: {
      user_id: 2,
      bill_id: 1,
      amount_due: 45.45,
      transactions_id: []
    }
  },

  transactions: {
    1: {
      payer_id: 1,
      split_id: 1,
      amount_payed 20.25,
      date: 01/01/2018
    },
    2: {
      payer_id: 2,
      split_id: 1,
      amount_payed 20.25,
      date: 01/01/2018

    },
    3: {
      payer_id: 1,
      split_id: 2,
      amount_payed 20.25,
      date: 01/01/2018
    }
  },

  comments: {
    1: {
      body: "this is too expensive",
      author_id: 1,
      bill_id: 2,
      Parent_Comment_ID: null,
      child_comments = [2,3]

    },
    2: {
      body: "cheap!",
      author_id: 2,
      bill_id: 2,
      Parent_Comment_ID: 1,
      child_comments = []
    },
    3: {
      body: "yes",
      author_id: 1,
      bill_id: 2,
      Parent_Comment_ID: 1,
      child_comments = []
    }
  }

}