```
entities: {
  users: {
    12: {
      id: 12,
      username: "Jack Lewis",
      board_memberships: [1, 2],
      card_memberships: [10, 23, 5],
      img_url: "http://fuzzypixel.com/static/photo/1x/001.jpg",
    },
    17: {
      id: 17,
      username: "John Tolkien",
      board_memberships: [1],
      card_memberships: [1, 22, 15],
      img_url: "http://fuzzypixel.com/static/photo/1x/003.jpg"
    }
  },
  boards: {
    1: {
      id: 1,
      title: "Inklings reunion",
      members: [12, 17],
      lists: [1, 2, 3],
      cards: [5, 2, 6],
      img_url: null,
      background_color: "green"
    },
    2: {
      id: 2,
      title: "Dawn Treader plot",
      members: [12],
      lists: [4, 5],
      cards: [1, 3, 4],
      img_url: "http://fuzzypixel.com/static/photo/1x/ocean.jpg",
      background_color: null
    },
  },
  lists: {
    1: {
      id: 1,
      board_id: 1,
      title: "Week before"
    },
    2: {
      id: 2,
      board_id: 1,
      title: "Day of"
    }    
  },
  cards: {
    1: {
      id: 1,
      board_id: 1,
      list_id: 1,
      members: [12],
      title: "Reserve room at Magdalene",
      description: "Find a less stuffy room with a fireplace",
      due_date: {07/03/1951 09:00},
      labels: [3]
    },
    2: {
      id: 2,
      board_id: 1,
      list_id: 2,
      members: [12, 17],
      title: "Learn a new Nordic language",
      description: "Compose a sonnet for discussion",
      due_date: {07/10/1951 13:00},
      labels: [4, 5]
    }
  },
  labels: {
    3: {
      id: 3,
      description: "Dreadfully boring"
      color: "grey"
    },
    4: {
      id: 4,
      description: "Easy"
      color: "light-green"
    }
  }
},
ui: {
  loading: true/false
},
errors: {
  signup: ["Password must be at least six characters"],
  login: ["Incorrect username/password combination"],
  boardForm: ["Board title cannot be blank"],
  listForm: ["List title cannot be blank"],
  cardForm: ["Card title cannot be blank"]
},
session: {
  currentUserId: 12
}
```

* Do `username` and `img_url` need to be included in state if they can be calculated from `user_id`?
