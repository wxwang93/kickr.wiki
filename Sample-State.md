{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "---",
        desc: "---",
        userID: 11,
      },
      2: {
        id: 2,
        title: "---",
        desc: "---",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "---",
        desc: "---",
        userID: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "---",
        photos: [1, 3],
        albums: [43, 35]        
      },
      25: {
        id: 25,
        username: "---",
        photos: [2],
        albums: [54, 31]
      }
    },
    comments: {
      10: {
        userId: 11,
        photoId: 1,
      },
      11: {
        userId: 25,
        photoId: 1,
      },
      12: {
        userId: 25,
        photoId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}