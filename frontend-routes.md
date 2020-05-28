## Frontend Routes

Components are organized as follows:

* Root
  * App
    * NavBar
    * main component

Routes defined in app - rendered in App, below NavBar

* `/`
  * `VideoIndex` - displays "recommended" (i.e. random) videos
    * `VideoIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ChannelContainer`
    * `ChannelHeader` - displays channel name, subscriber count, and whether current user is subscribed
    * `VideoIndex` - displays videos uploaded by the channel
      * `VideoIndexItem`
* `/videos/:videoId`
  * `VideoContainer`
    * `VideoPlayer`
    * `VideoInfoContainer` - displays title, view count, upload date, like/dislike counts, like/dislike button, uploader, and description
      * some more granular components for the elements mentioned above
  * `CommentContainer` - displays comment count
    * `CommentForm`
    * `CommentIndex` - comments can be sorted by net upvotes or date
      * `CommentIndexItem` - displays author, date, body, net upvotes, upvote/downvote buttons, reply button
* `/search/:searchTerm`
  * `SearchIndex`
    * can filter results by channel or video
    * video results can be sorted by view count, date, net likes, or like/dislike ratio
    * channel results can be sorted by subscriber count or video count
    * `SearchIndexItem`
      * video: displays thumbnail, title, uploader, view count, date, and description preview
      * channel: displays avatar, username, subscriber count, video count, and subscribe button
* `/upload`
  * `VideoForm`
* `/subscriptions` (bonus)
  * `VideoIndex` - displays videos from subscribed channels in chronological order
    * `VideoIndexItem`