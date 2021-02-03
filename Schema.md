### Schema

# Postgres Database Schema

### `Users`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email`| string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`recently_played` | integer | array: true, default: []
`created_at ` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `recently_played` will hold ids of songs and playlists

### `Playlists`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* index on `[:title, :user_id] unique: true`

### `Songs On Playlist`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`song_id` | integer | not null, foreign_key
`playlist_id` | integer | not null, foreign_key

* `song_id` references `songs`
* `playlist_id` references `playlists`
* Is a joins table

### `Album`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`title` | string | not null
`song_id` | integer | not null, foreign_key
`artist_id` | integer | not null, foreign_key


* `song_id` references `songs`
* `artist_id` references `artist`
* index on `id, song_id, artist_id`

### `Songs`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`title` | string | not null
`album_id` | integer | not null, foreign_key
`artist_id` | integer | not null, foreign_key
`ord` | integer | not null, foreign_key

* `album_id` references `albums`
* `artist_id` references `artist`
* index on `id, song_id, artist_id`

### `Artists`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`name` | string | not null
`album_id` | integer | not null, foreign_key
`song_id` | integer | not null, foreign_key

* `album_id` references `albums`
* `song_id` references `songs`
* index on `id, song_id, album_id`






