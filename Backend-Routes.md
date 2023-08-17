# Backend Routes

## API Endpoints
### `users`
* `GET /api/user` - Returns information about User including their hosted events, rsvps, and bookmarks. Requires login.
* `POST /api/user` - User sign up

### `session`
* `GET /api/session` - Restore session
* `POST /api/user` - Login a User
* `DELETE /api/user` - Logout a User

### `events`
* `GET /api/events` - Return all events
* `GET /api/events/:event_id` - Return specific information for event
* `POST /api/events` - Create a new event
* `PATCH /api/events/:event_id` - Edit owned event, requires host login.
* `DELETE /api/events/:event_id` - Delete an owned event, requires host login.

### `tickets`
* `POST /api/tickets` - Create a RSVP. Requires user login
* `DELETE /api/tickets/:ticket_id` - Delete a RSVP. Requires user login

### `bookmarks`
* `POST /api/bookmark` - Create a bookmark. Requires user login
* `DELETE /api/bookmark/:bookmark_id` - Delete a bookmark. Requires user login

### `categories`
* `GET /api/category` - Get all categories
* `POST /api/category` - Create a category
* `DELETE /api/category/category_id` - Delete a category