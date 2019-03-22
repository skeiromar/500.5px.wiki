# Sample State

```js
{
  entities: {
    pictures: {
      1: {
        id: 1,
        picture: "some_picture_url",
        authorId: 19,
        likeIds: [1, 35],
        commentIds: [1,2,3]
      },
      2: {
        id: 2,
        picture: "some_picture_url_2",
        authorId: 29,
        likeIds: [14, 15],
        commentIds: [12,22,13]
      },
      3: {
        id: 3,
        picture: "some_picture_url_3",
        authorId: 3,
        likeIds: [2, 3],
        commentIds: [11,62,93]
      }
    },
    comments: {
      11: {
        body: 'hey, really like the picture',
        userId: 1,
        pictureId: 3
      }
    },
    likes: {
      1: {
        userId: 1,
        pictureId: 1,
      }
    }
    users: {
      1: {
        id: 1,
        username: "some_person",
        pictureIds: [1, 2, 5, 7],
        likeIds: [1, 5, 9],
        commentIds: [11,62,93]
      },
      2: {
        id: 2,
        username: "some_person_2",
        pictureIds: [10, 12],
        likeIds: [11, 15],
        commentIds: [112,621,939]
      }
    }
  },
  errors: {
    login: ["Incorrect username or password"],
    pictureForm: ["Picture description cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```