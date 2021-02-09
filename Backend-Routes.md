# **Backend Routes**

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `playlists`
* `GET /api/playlists/:id` - returns a specific playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edits a playlist
* `DELETE api/playlists/:id` - removes a playlist

### `Albums`
* `GET /api/albums/:id` - returns a specific album

### `Artists`
* `GET /api/artists` - returns all artists
* `GET /api/artists/:id` - returns a specific artist