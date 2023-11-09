```js
{
    entities: {
                users: {
                        1: {
                            userId: 1
                            email: "harrypotter@hogwarts.com",
                            displayName: "HarryPotter",
                            photoURL: "/images/H.png",
                            userStatus: "Fighting Voldemort",
                            directMessages: [1,2,3],
                            channels: [3,4,6]
                        },
                        2: {
                            userId: 2
                            email: "herminoegranger@hogwarts.com",
                            displayName: "Hermione Granger",
                            photoURL: "/images/H.png",
                            userStatus: "In the library",
                            directMessages: [1,2,3],
                            channels: [3,4,6]
                        },
                        3: {
                            userId: 3
                            email: "ronweasley@hogwarts.com",
                            displayName: "Ron Weasley",
                            photoURL: "/images/R.png",
                            userStatus: "Wasting time",
                            directMessages: [1,2,3],
                            channels: [3,4,6]
                        }
                       },
             messages: {
                        1: {
                            messageId: 1
                            body: "Have you seen the horcrux"
                            createdAt: "2PM, 1 August 1991"
                            authorId: 1
                            conversationId: 3
                            conversationType: directMessage
                        },
                        2: {
                            messageId: 2
                            body: "It's in the ring"
                            createdAt: "2:02PM, 1 August 1991"
                            authorId: 2
                            conversationId: 1
                            conversationType: directMessage
                        },
                        3: {
                            messageId: 3
                            body: "Let's break it"
                            createdAt: "2:03PM, 1 August 1991"
                            authorId: 3
                            conversationId: 1
                            conversationType: channel
                        }
                       },
       directMessages: {
                        1: {
                            members: [1,2,3]
                            messages: [1,2,3] // Arranged in the order of created_at   
                        },
                        2: {
                            members: [1,2,3]
                            messages: [3,4,5] // Arranged in the order of created_at
                        },
                        3: {
                            members: [1,2,3]
                            messages: [1,2,3] // Arranged in the order of created_at
                        }
                       },
             channels: {
                        1: {
                            channelName: "Gryffindor", 
                            members: [1,2,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                        },
                        2: {
                            channelName: "Slytherin", 
                            members: [4,5,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                        },
                        3: {
                            channelName: "Hufflepuff", 
                            members: [4,5,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                    
                        }
                       },
              session: {
                          currentUser: {
                            userId: 1
                            email: "harrypotter@hogwarts.com",
                            displayName: "HarryPotter",
                            photoURL: "/images/H.png",
                            userStatus: "Fighting Voldemort"
                          }
                       },
               errors: {
                          login: ["Invalid credentials"],
                          signup: ['email not valid","password too short"],
                          access: ['User does not have access']  
                       },
                   ui: {
                        loading: false,
                        theme: day/ night
                       }
}