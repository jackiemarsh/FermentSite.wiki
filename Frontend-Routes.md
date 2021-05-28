Components tree:

-   `Root`
    -   `App`
        -   `NavBar`
        -   (Main Component)
        -   `Footer`

Routes: will render components between `NavBar` and `Footer` (in `App`).

-   `/`
    -   `Splash`
-   `/signup`
    -   `SessionForm`
-   `/login`
    -   `LoginForm`
-  `/home`
    -   `EventIndex`
        -   `EventIndexItem`
-   `/users/:userId`
    -   `UserProfile`
    -   `EventIndex`
        -   `EventIndexItem`
-   `/events/new`
    -   `CreateEventForm`
-   `/events/:eventId`
    -   `EventShow`
-   `/events/:eventId/edit`
    -   `EditEventForm`
