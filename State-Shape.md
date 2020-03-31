```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'cperea1995@gmail.com',
                username: 'cperea1995'
            },
            2: {
                id: 4,
                email: 'nosoja6569@ismailgul.net'
                username: 'Extexarc'
            },
            3: {
                id: 3,
                email: 'migiy13109@fft-mail.com'
                preferred_name: 'PositiveChrono'
            },
            4: {
                id: 4,
                email: 'cakag60922@itiomail.com'
                preferred_name: 'Gazettech'
            }
        },
        artists: {
            35: {
                id: 35,
                artist_name: 'Lizzo',
                albumIds: [683],
                songIds: [728, 963, 4293]
            },
            128: {
                id: 128,
                artist_name: 'Beyoncé',
                albumIds: [28, 301],
                songIds: [249, 68, 18, 26]
            },
            96: {
                id: 96,
                artist_name: 'Frank Ocean',
                albumIds: [508],
                songIds: [533, 2045]
            }
        },
        albums: {
            301: {
                id: 301,
                album_name: 'Lemonade'
                artworkUrl: 'www.slayallday.com/711',
                artistId: 128,
                songIds: [249, 68]
            },
            28: {
                id: 28,
                album_name: 'BDay',
                artworkUrl: 'www.slayallday.com/09041981',
                artistId: 128,
                songIds: [18, 26]
            },
            683: {
                id: 683,
                album_name: 'Cuz I Love You',
                artworkUrl: 'www.lizzobeeating.com/123456',
                artistId: 35,
                songIds: [728, 963, 4293],
            },
            508: {
                id: 508,
                album_name: 'channel ORANGE',
                artworkUrl: 'outmag.com/8234765',
                artistId: 96,
                songIds: [533, 2045]
            }
        },
        songs: {
            728: {
                id: 728,
                title: 'Juice',
                audioUrl: 'www.music.com/974394',
                albumId: 683,
                artistId: 35
            },
            249: {
                id: 249,
                title: 'Formation',
                audioUrl: 'www.music.com/974374',
                albumId: 301,
                artistId: 128
            },
            963: {
                id: 963,
                title: 'Tempo',
                audioUrl: 'www.music.com/294385',
                albumId: 683,
                artistId: 35
            },
            533: {
                id: 533,
                title: 'Thinkin Bout You',
                audioUrl: 'www.music.com/438734',
                albumId: 508,
                artistId: 96
            }
        },
        playlists: {
            23: {
                id: 23,
                name: 'This is Beyoncé',
                userId: 1
            },
            111: {
                id: 111,
                name: 'Gym Joints',
                userId: 2
            },
            537: {
                id: 537,
                name: 'Slow Jamz',
                userId: 3
            },
            823: {
                id: 823,
                name: 'Liked Songs',
                userId: 4
            }
        },
        playlistSongs: {
            1: {
                id: 1,
                playlistId: 23,
                songId: 249
            },
            2: {
                id: 2,
                playlistId: 23,
                songId: 68
            },
            3: {
                id: 3,
                playlistId: 23,
                songId: 18
            },
            4: {
                id: 4,
                playlistId: 23,
                songId: 26
            },
            5: {
                id: 5,
                playlistId: 111,
                songId: 533
            }
        },
        ui: {
            loading: true
        },
        errors: {
            login: ["Incorrect username/password combination"],
            sign_up: ["asdasdasd"]
        },
        session: {
            currentUserId: 2 
        }
    }
} 
```