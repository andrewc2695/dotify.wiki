### Schema

# Postgres Database Schema

### `users`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email`| string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at ` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


### `playlists`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`description` | text | null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* index on `[:title, :user_id] unique: true`
* index on `user_id`

### `songs_on_playlist`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`song_id` | integer | not null, foreign_key
`playlist_id` | integer | not null, foreign_key

* `song_id` references `songs`
* `playlist_id` references `playlists`
* index on `song_id`
* index on `playlist_id`

### `albums`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`title` | string | not null
`artist_id` | integer | not null, foreign_key
`year` | integer | not null

* `artist_id` references `artist`
* index on `artist_id`

### `songs`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`title` | string | not null
`album_id` | integer | not null, foreign_key
`ord` | integer | not null

* `album_id` references `albums`
* index on `album_id`

### `artists`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key, indexed
`name` | string | not null







