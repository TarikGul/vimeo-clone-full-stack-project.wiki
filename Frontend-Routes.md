My components are organized as follows:
  * `Root`
    * `App`
      * `NavBar`
      * `Main Component Container`
      * `Footer`
The following rotes, defined in `App`, will render components between `NavBar` and `Footer`

* `/`
  * `splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/userFeed`
  * `VideoIndex` -Here we are just rendering the thumbnail of the video content, not video_url
    * `VideoIndexItem`
      * `CommentIndexItem`
* `/video/new`
  * `VideoForm`
* `/video/:video_id`
  * `VideoShow`
* `/video/:video_id/edit`
  * `VideoForm`

 