# Sample State

```js
{
  entities: {
    pictures: {
      1: {
        id: 1,
        picture: "some_picture_url",
        title: 'a pic I took',
        authorId: 19,
        likerIds: [1, 35],
        numLikes: 5,
        commentIds: [1,2,3]
      },
      2: {
        id: 2,
        picture: "some_picture_url_2",
        title: 'some picture',
        authorId: 29,
        likerIds: [14, 15],
        numLikes: 3,
        commentIds: [12,22,13]
      }
    },
    comments: {
      11: {
        body: 'hey, really like the picture',
        userId: 1,
        pictureId: 3
      }
    },
    users: {
      1: {
        id: 1,
        username: "some_person",
        followerIds: [1,2,3],
        followedIds: [1,2,5],
        pictureIds: [1, 2, 5, 7],
        likedPictureIds: [1, 5, 9],
        commentIds: [11,62,93]
      },
      2: {
        id: 2,
        username: "some_person_2",
        followerIds: [1,2,3],
        followedIds: [1,2,5],
        pictureIds: [10, 12],
        likedPictureIds: [11, 15],
        commentIds: [112,621,939]
      }
    }
  },
  errors: {
    login: ["Incorrect username or password"],
    pictureForm: ["Picture title or description cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```