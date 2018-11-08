Slack_State-
            |

            users   --|
                      |
                      1|---|fname: Paul
                           |lname: Barnabic
                           |username: paul_barnabic
                           |id: 1
                           |sent_message_ids:[1,2,3,4]
                           |received_message_ids:[5]

                      2|---|fname: Paul
                           |lname: Barnabic
                           |username: paul_barnabic1
                           |id: 2
                           |sent_message_ids:[5]
                           |received_message_ids:[1,2,3]

                      3|---|fname: Paul
                           |lname: Barnabic
                           |username: paul_barnabic2
                           |id: 3
                           |sent_message_ids:[]
                           |received_message_ids:[]

                      |ids:[1,2,3] 
            |
            teams   --|
                      |
                      1|---|team_name: OneSweetTeam
                           |admin_id: 1
                           |id: 1
                           |member_ids: [1,2,3]
                           |message_ids:[4]

                      2|---|team_name: AnotherSweetTeam
                           |admin_id: 3
                           |id: 2
                           |member_ids: [2,3]  
                           |message_ids:[]               

                      3|---|team_name: AnAlrightTeam
                           |admin_id: 1
                           |id: 3
                           |member_ids: [1,2]
                           |message_ids:[]               

                       |ids:[1,2,3]      
            |                      

            messages ---|
                        |
                        1|---|sender_id: 1
                             |recipient_id: 2
                             |team_id: -1
                             |body: "Have you arrived at the office yet?"

                        2|---|sender_id: 1
                             |recipient_id: 2
                             |team_id: -1
                             |body: "Hello?"

                        3|---|sender_id: 1
                             |recipient_id: 2
                             |team_id: -1
                             |body: "Are you there?????"

                        4|---|sender_id: 1
                             |recipient_id: -1
                             |team_id: 1
                             |body: "Has anyone seen Paul? Is he at the office?"

                        5|---|sender_id: 2
                             |recipient_id: 1
                             |team_id: -1
                             |body: "Hey, sorry, I just woke up."

                         |[1,2,3,4,5]               

-------------


