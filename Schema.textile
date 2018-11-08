| Users           |              |          |
|-----------------|--------------|--------- |
| fname           | string       | Not Null |
| lname           | string       | Not Null |
| username        | string       | Not Null |
| password_digest | string       | Not Null |
|                 | timestamps   | Not Null |

| Teams         |            |          |
|---------------|------------|----------|
| team_name     | string     | Not Null |
| team_admin_id | integer    | Not Null |
|               | timestamps | Not Null |

| Team Memberships |            |          |
|------------------|------------|----------|
| user_id          | integer    | Not Null |
| team_id          | integer    | Not Null |
|                  | timestamps | Not Null |

| Messages     |            |          |
|--------------|------------|----------|
| sender_id    | integer    | Not Null |
| team_id      | integer    |          |
| recipient_id | integer    |          |
| body         | text       | Not Null |
|              | timestamps | Not Null |
|              |            |          |
