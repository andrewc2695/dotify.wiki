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
* `GET /api/playlists/user/:id` - retrieves all playlists for specific user

### `albums`
* `GET /api/albums/:id` - returns a specific album

### `artists`
* `GET /api/artists` - returns all artists
* `GET /api/artists/:id` - returns a specific artist

### `songs_on_playlists`
* `POST /api/songs_on_playlists/' - add a song to a playlist
* `DELETE /api/songs_on_playlist/:id` - remove a song from playlist

### `searches`
* `GET /api/searches/:search` - custom route, searches the data base (albums, artists, songs) for the :search wildcard
* `GET /api/searches_all` - custom routes, retrieves the whole data base (albums, artists, songs)