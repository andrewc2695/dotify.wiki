# **Backend Routes**

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` return the User information of playlists and recently played.
* `POST /api/users` sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `playlists`
* `GET /api/user/:id/playlists` - returns a users playlists
* `GET /api/playlists/:id` - returns a specific playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists` - edits a playlist
* `DELETE api/playlists/:id` - removes a playlist