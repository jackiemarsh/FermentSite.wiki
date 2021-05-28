Components tree:

-   `Root`
    -   `App`
        -   `NavBar`
        -   (Main Component)
        -   `Footer`

Routes: will render between `NavBar` and `Footer` (in `App`).

-   `/`
    -   `Splash`
-   `/login`
    -   `LoginForm`
-   `/signup`
    -   `SignUpForm`
-   `/users/:userId`
    -   `Profile Component`
    -   `EventIndex`
        -   `EventIndexItem`
-   `/users/:userId/bookmarks/events`
    -   `EventIndex`
        -   `EventIndexItem`
-   `/create`
    -   `CreateEventForm`
-   `/events/:eventId`
    -   `EventShow`
-   `/events/:eventId/edit`
    -   `EditEventForm`
