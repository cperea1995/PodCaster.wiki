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
                email: 'nosoja6569@ismailgul.net',
                username: 'Extexarc'
            },
            3: {
                id: 3,
                email: 'migiy13109@fft-mail.com',
                preferred_name: 'PositiveChrono'
            },
            4: {
                id: 4,
                email: 'cakag60922@itiomail.com',
                preferred_name: 'Gazettech'
            }
        },
        casters: {
            17: {
                id: 17,
                caster_name: 'Joe Rogan',
                podcastIds: [52, 14, 37],
                episodeIds: [942, 297, 142]
            },
            84: {
                id: 84,
                caster_name: 'Joe Budden',
                podcastIds: [652, 204, 197],
                episodeIds: [82, 264, 163]
            },
            115: {
                id: 115,
                caster_name: 'NPR',
                podcastIds: [436, 214, 796],
                episodeIds: [204, 316, 892]
            }
        },
        podcasts: {
            254: {
                id: 254,
                name: 'The Joe Rogan Experience',
                artworkUrl: 'www.artwork.com',
                casterId: 17,
                episodeIds: [942, 297, 142]
            },
            347: {
                id: 347,
                name: 'The Joe Budden Podcast',
                artworkUrl: 'www.artwork.com',
                casterId: 84,
                episodeIds: [82, 264, 163]
            },
            49: {
                id: 49,
                name: 'TED Radio Hour',
                artworkUrl: 'www.artwork.com',
                casterId: 115,
                episodeIds: [204, 316, 892]
            }
        },
        episodes: {
            1447: {
                id: 1447,
                title: 'Tom Segura',
                audioUrl: 'www.audio.com',
                podcastId: 254,
                casterId: 17
            },
            150: {
                id: 150,
                title: 'Dry Snitching',
                audioUrl: 'www.audio.com',
                podcastId: 347,
                casterId: 84
            },
            330: {
                id: 330,
                title: 'Uncharted',
                audioUrl: 'www.audio.com',
                podcastId: 49,
                casterId: 115
            }
        },
        playlists: {
            67: {
                id: 67,
                name: 'Entertainment',
                userId: 1
            },
            13: {
                id: 13,
                name: 'Hip Hop News',
                userId: 2
            },
            25: {
                id: 25,
                name: 'TED Talks',
                userId: 3
            }
        },
        playlistEpisodes: {
            34: {
                id: 34,
                playlistId: 67,
                episodeId: 1447
            },
            87: {
                id: 87,
                playlistId: 13,
                episodeId: 150
            },
            113: {
                id: 113,
                playlistId: 25,
                episodeId: 330
            }
        },
        ui: {
            loading: true
        },
        errors: {
            login: ["Incorrect username/password combination"],
            playlistForm: ["Playlist title cannot be left blank"]
        },
        session: {
            currentUserId: 2 
        }
    }
} 
```