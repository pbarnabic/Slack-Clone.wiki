`>  create_table "user", force: :cascade do |t|`
`>      t.string "fname"`
`>      t.string "lname"`
`>      t.string "username"`
`>      t.string "password_digest"`
`>      t.datetime "created_at", null: false`
`>      t.datetime "updated_at", null: false`
`>    end`

`>   create_table "teams", force: :cascade do |t|`
`>     t.string "team_name"`
`>     t.integer "team_admin_id"`
`>     t.datetime "created_at", null: false`
`>     t.datetime "updated_at", null: false`
`>   end`

`>   create_table "team_memberships", force: :cascade do |t|`
`>     t.integer "user_id"`
`>     t.integer "team_id"`
`>     t.datetime "created_at", null: false`
`>     t.datetime "updated_at", null: false`
`>   end`

`>   create_table "messages", force: :cascade do |t|`
`>     t.integer "sender_id", null: false`
`>     t.integer "team_id" #recipient if group message`
`>     t.integer "recipient_id" #recipient if direct message`
`>     t.string "body", null: false`
`>     t.datetime "created_at", null: false`
`>     t.datetime "updated_at", null: false`
`>   end`
