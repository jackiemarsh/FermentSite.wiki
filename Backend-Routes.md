HTML
----

-   `GET /` `StaticPagesController#root`

API Endpoints
-----------------------------------------------------------------------------------------

### `users`

-   `GET /api/users` - returns the user information of authored events and rsvp-ed events
-   `POST /api/users` - sign up

### `session`

-   `POST /api/session` - log in
-   `DELETE /api/session` - log out

### `events`

-   `GET /api/events` - returns list of events (filtered by `data`/`params`)
-   `GET /api/event/:id` - returns specific event
-   `POST /api/event` - creates an event
-   `PATCH /api/event/:id` - edits an event
-   `DELETE /api/event/:id` - deletes an event
