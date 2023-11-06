```js
{
    entities: {
                users: {1:{
                        user_id: 1
                        username: "harry_potter"
                        },
                        2:{
                        user_id: 2,
                        username: "herminone_granger"
                        },
                        3:{
                        user_id: 3,
                        username: "ron_weasley"
                        }
                         },
                messages: {1:{
                            message_id: 1
                            body: "Have you seen the horcrux"
                            created_at: "2PM, 1 August 1991"
                            author_id: 1
                            group_id: 3
                            group_type: dm
                            },
                        2:{
                            message_id: 2
                            body: "It's in the ring"
                            created_at: "2:02PM, 1 August 1991"
                            author_id: 2
                            group_id: 3
                            group_type: dm
                            },
                        3:{
                            message_id: 3
                            body: "Let's break it"
                            created_at: "2:03PM, 1 August 1991"
                            author_id: 3
                            group_id: 3
                            group_type: dm
                            }
                        },
                dms: {1:{
                        messages: [1,2,3] // Arranged in the order of created_at
                        members: [1,2,3]
                        },
                    2:{
                        messages: [3,4,5] // Arranged in the order of created_at
                        members: [1,2,3]
                        },
                    3:{
                        messages: [1,2,3] // Arranged in the order of created_at
                        members: [1,2,3]
                        }
                    },
                channels: {1:{
                            channel_name: "Gryffindor", 
                            members: [1,2,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                            },
                        2:{
                            channel_name: "Slytherin", 
                            members: [4,5,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                            },
                        3:{
                            channel_name: "Hufflepuff", 
                            members: [4,5,3],
                            messages: [7,8,9] // Arranged in the order of created_at
                            }
                        }
                 },
    session: {
              current_user: 2
             },
    errors: {
             login: ["Invalid credentials"] 
             message: ["message body cannot be blank"]
              },
    ui: {
      loading: false,
      theme: day/ night
       }
}