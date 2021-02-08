
```js 
{ entities: {
    users: {
      1: {
        id: 1,
        username: "ABC_Disorder",
        email: "abc@gmail.com",
      },
    },
    playlists: {
      6: {
        id: 6,
        title: "My Awesome Playlist",
        user_id: 1,
        mediaUrl: AWS url,
      }
    },
    songsOnPlayslist: {
      1: {
        id: 1,
        song_id: 7,
        playlist_id: 6,
      },
    },
    album: {
      4: {
        id: 3,
        title: 'Space 1992: Rise of the Chaos Wizards',
        artist_id: 2,
        mediaUrl: AWS url
      },
    },
    song: {
      7: {
        id: 7,
        title: 'Rise Of The Chaos Wizards',
        album_id: 3,
        ORD: 2,
      },
    },
    artists: {
      2: {
        id: 2,
        name: 'Gloryhammer',
        mediaUrl: AWS url,
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { 
    currentUserId: 1
  },
  currentSong: {
    currentSongId: 7
  }, 
}
```