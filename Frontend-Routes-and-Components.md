# Frontend Routes
* `/`
  * `Main`
  * `EventIndex`
    * `EventItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/events/:eventId`
  * `EventShow`
* `/events/new`
  * `EventForm`
* `/events/:eventId/edit`
  * `EventForm`
NOTE: Consider breaking up into two tabs: hosted, rsvp/bookmarked?
* `/user/:userId`
  * `ProfileComponent`
  * `EventIndex`
    * `EventItem`
  * `RSVPIndex`
    * `RSPVItem`
  * `BookmarkIndex`
    * `BookmarkItem`