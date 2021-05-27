{

    entities: {

        events: {

            1: {

                id: 1,

                title: "20th Annual Beer Fest on the Bay",

                description: "Are you a beer lover who wants to taste as many beers as possible or are you an aficionado seeking out the rarest brews? With over 50 craft brewers represented, we have something for everyone",

                location: "San Francisco",

                startDate: 2021 / 07 / 15,

                authorId: 1,
    
    },

            2: {

                id: 2,

                title: "Homebrew Competition",

                description: "Put your homebrew to the test!",

                location: "San Francisco",

                startDate: 2021 / 06 / 23,

                authorId: 2

            },

            3: {

                id: 3,

                title: "Barleywine Fest",

                description: "Sample the largest selection of this unique and niche style, and cast your vote on which one is your favorite",

                location: "San Francisco",

                startDate: 2021 / 08 / 03,

                authorId: 3

            }

        },

        users: {

            1: {

                id: 1,

                username: "ilovefedoras",

                email: "garrettoliver@gmail.com",

                authoredEvents: [1],

                eventRsvps: [2, 3],
    
    },

            2: {

                id: 2,

                username: "thegdfther",

                email: "michael.jackson@yahoo.com",

                authoredEvents: [2,

                eventRsvps: [1]
    
    },

            3: {

                id: 3,

                username: "callmefritz",

                email: "fritz@maytag.com",

                authoredEvents: [3],

                eventRsvps: [1]

            }

        }

    },

    ui: {

        loading: true

    },

    errors: {

        createEvent: ["Cannot leave date blank"], ["Cannot leave description blank"],

            login: ["Incorrect username/password"],
    
    },

    session: {

        currentUserId: 1

    }

}