```js
 {
    entities: {
        users: {
            1: {
                id: 1,
                username: "JonJohn"
            },
            2: {
                id: 2,
                username: "Smiles"
            },
            3: {
                id:3
                username:"Daniel"
            }
        },
        websites: {
            1: {
                title: 'aAwards',
                url: 'www.aAwards.com',
                description: "a clone of awwwards.com" ,
                img_url: null,
                user_id: 1,
                score_avg: 9.8 
            },
            2: { 
                title: 'aAopen',
                url: 'https://open.appacademy.io',
                description: "Daniels perferct work on aA open " ,
                img_url: null,
                user_id: 3,
                score_avg: 9.0 
            },
            votes:[user_id, user_id]
        },
        comments: {
            1: {
                body: "THIS IS AMAZING ",
                user_id: 2,
                website_id: 1 
            },
            2: {
                body: "JonJohns site is better" ,
                user_id: 2,
                website_id: 2
            }
        },
        collections:{
            1: {
                title: "Best Sites",
                body: "my collection of best sites",
                author: 1
                // most likely need an array of website IDs that a get request is ran on all of when someone clicks on the collection 
            },
            2: {
                title: "sites that make me chuckle" ,
                body: "all the webpages i get a laugh from (lets be honest thats everything )",
                author: 2
            }
        },
        jobs:{
            1: {
                title: "Front End Dev" ,
                body: "Fun work Enviroment looking for a Front end Dev to make them Dope CSS style sheets",
                location: "San Fransisco"
            },
            2: {
                title: "UX Dev" ,
                body: "Looking for a Dev that puts User Experince first" ,
                location: "My place"
            }
        },
        talent:{
            1: {
                user_id //displays user info
            },
            2: {
                user_id //displays user info
            }
        },
    },
    ui: {
        modalOpen: true,
        loading: true,
        waveForm: true
    },
    session: {
        currentUser: 2
    },
    errors: {
        userErrors: [],
        sessionErrors: [],
        playbackErrors: []
    }
}
```