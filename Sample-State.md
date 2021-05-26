{
  entities: {
    events: {
      1: {
        id: 1,
        title: "20th Annual Beer Fest on the Bay",
        description: "Are you a beer lover who wants to taste as many beers as possible or are you an aficionado seeking out the rarest brews? With over 50 craft brewers represented, we have something for everyone",
        startDate: 2021/07/15
        ownerId: 1,
      },
      2: {
        id: 2,
        title: "Homebrew Competition",
        description: "Put your homebrew to the test!",
        startDate: 2021/06/23
        ownerId: 2
      },
      3: {
        id: 3,
        title: "Barleywine Fest",
        description: "Sample the largest selection of this unique and niche style, and cast your vote on which one is your favorite",
        startDate: 2021/08/03
        ownerId: 3
      }
    },
    users: {
      1: {
        id: 1,
        firstName: Clifford,
        lastName: the Big Red Dog,
        email: "dogs@dogs.com",
        registeredEventIds: [1, 2],
        bookmarkedEventIds: [3],
      },
      2: {
        id: 2,
        firstName: Bob,
        lastName: Scares,
        email: "headzombie@zombies.com",
        hostedEventIds: [3],
        registeredEventIds: [2, 3],
        bookmarkedEventIds: [1],
      }
      3: {
        id: 3,
        firstName: Jeff,
        lastName: Abel,
        email: "excision@headbangers.com",
        hostedEventIds: [2],
        registeredEventIds: [2],
      }
    }
  },
  ui: {
    loading: true,
    modals: 'registrationModal',
  },
  errors: {
    signup: ["Please enter a valid email address"], ["Password must be a minimum of 6 characters"],
    login: ["Incorrect password"],
  },
  session: { currentUserId: 1 }
}