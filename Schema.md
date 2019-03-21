## `users`

column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`email` | string | not null, index, unique
`fname` | string | not null
`lname` | string | not null
`img_url` | string |
`password_digest` | integer | not null
`session_token` | integer | not null, index, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `spots`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`host_id` | integer | not null, foreign key
`name` | string | not null
`rate` | integer | not null
`num_guests` | integer | not null
`bedrooms` | integer | not null
`bathrooms` | integer | not null
`amenities` | string |
`img_url` | string |
`description` | text | 
`address` | string | not null, index, unique
`lat` | decimal | not null
`lng` | decimal | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `bookings`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | integer | not null, foreign key
`guest_id` | integer | not null, foreign key
`start_date` | date | not null
`end_date` | date | not null
`num_guests` | integer | not null
`total_rate` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `reviews`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | integer | not null, foreign key
`guest_id` | integer | not null, foreign key
`title` | string | not null
`body` | text | not null
`rating` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `amenities`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`type` | string | not null


## `messages`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`host_id` | integer | not null, foreign key
`guest_id` | integer | not null, foreign key
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null


