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
* `GET /api/playlists/:playlistId` - returns a specific playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:playlistId` - edits a playlist
* `DELETE api/playlists/:playlistId` - removes a playlist

### `Albums`
* `GET /api/albums/:albumId` - returns a specific album

### `Artists`
* `GET /api/artists` - returns all artists
* `GET /api/artists/:artistId` - returns a specific artist