`users`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email     `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

--- 