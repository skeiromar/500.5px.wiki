## Frontend Routes

Our components are organized as follows:

+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `Pictures`
    + `PictureItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `Pictures`
    + `PictureItem`
  + `Followers`
    + `FollowItem`
  + `Follows`
    + `FollowItem`
+ `/Pictures/new`
  + `PictureForm`
+ `/Pictures/:pictureId`
  + `PictureShow`
+ `/Pictures/:pictureId/edit`
  + `PictureForm`