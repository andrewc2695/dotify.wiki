```js 
{ entities: {
    users: {
      1: {
        id: 1,
        username: "ABC_Disorder",
        email: "abc@gmail.com",
        recently_played: [6]
      }
    },
    playlists: {
      6: {
        id: 6,
        title: "My Awesome Playlist",
        user_id: 1
      }
    },
    songs_on_playslist: {
      1: {
        id: 1
        song_id: 7,
        playlidt_id: 6
      }
    }
    album: {
      4: {
        id: 3,
        title: 'Space 1992: Rise of the Chaos Wizards'
        artisit_id: 2
      }
    },
    song: {
      7: {
        id: 7,
        title: 'Rise Of The Chaos Wizards',
        album_id: 3,
        ORD: 2
      }
    },
    artists: {
      2: {
        id: 2
        name: 'Gloryhammer'
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  }
  errors: {
    login: ["Incorrect username/password combination"],
    playListForm: ["Playlist Title cannot be blank", "Duplicate Song Added", "Title already 
                   exists in your playlists"],
  },
  session: { currentUserId: 1}
}
```