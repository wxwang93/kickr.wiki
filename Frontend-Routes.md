Components are organized like so:

* Root
  * App
    * NavBar (search bar
    * Main Component(photo index if signed in, if not then photo greeting)
    * Footer

The following routes defined in App will render main components:

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /explore
  * PhotoIndex
   * PhotoIndexItem
* /users/:userId
  * ProfileComponent
  * PhotoIndex
    * PhotoIndexItem(only ones with corresponding userId)
* /photos/new
  * PhotoForm
* /photos/:photoId
  * PhotoShow
    *CommentIndex
      *CommentIndexItem
* /photos/:photoId/edit
  * PhotoForm
* /albums/new
  * AlbumForm
* /albums/:photoId
  * AlbumShow
* /albums/:photoId/edit
  * AlbumForm

