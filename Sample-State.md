
```js 
{ entities: {
    users: {
      1: {
        id: 1,
        username: "ABC_Disorder",
      },
    },
    playlists: {
      6: {
        id: 6,
        title: "My Awesome Playlist",
        userId: 1,
        mediaUrl: "https://www.google.com/searchq=gloryhammer+rise+of+the+chaos+wizards&source=lnms&tbm=isch&sa=X&ved=2ahUKEwid6-nOn9vuAhXUpZ4KHXGgA04Q_AUoBHoECA8QBg&biw=1137&bih=702&dpr=2#imgrc=lJKZFB2M9L7ltM",
      }
    },
    songsOnPlayslist: {
      1: {
        id: 1,
        songId: 7,
        playlist_id: 6,
      },
    },
    albums: {
      4: {
        id: 3,
        title: 'Space 1992: Rise of the Chaos Wizards',
        artistId: 2,
        mediaUrl: "https://www.google.com/searchq=gloryhammer+rise+of+the+chaos+wizards&source=lnms&tbm=isch&sa=X&ved=2ahUKEwid6-nOn9vuAhXUpZ4KHXGgA04Q_AUoBHoECA8QBg&biw=1137&bih=702&dpr=2#imgrc=lJKZFB2M9L7ltM",
      },
    },
    songs: {
      7: {
        id: 7,
        title: 'Rise Of The Chaos Wizards',
        albumId: 3,
        ORD: 2,
      },
    },
    artists: {
      2: {
        id: 2,
        name: 'Gloryhammer',
        mediaUrl: "mediaUrl https://www.google.com/searchq=gloryhammer+rise+of+the+chaos+wizards&source=lnms&tbm=isch&sa=X&ved=2ahUKEwid6-nOn9vuAhXUpZ4KHXGgA04Q_AUoBHoECA8QBg&biw=1137&bih=702&dpr=2#imgrc=lJKZFB2M9L7ltM",
      },
    },
  },
  currentSong: {
    audio { Audio },
  },
  searches: {
    songs: {
        id: 7,
        title: 'Rise Of The Chaos Wizards',
        albumId: 3,
        ORD: 2,
    }, 
    albums: {},
    artists: {},
  },
  ui: {
    modal: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { 
    currentUserId: 1,
  },
  currentSong: {
    currentSongId: 7,
  }, 
}
```