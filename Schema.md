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
* index on `email` unique: true
* index on `session_token` unique: true


## `spots`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`host_id` | integer | not null, foreign key
`name` | string | not null
`type` | string | not null
`rate` | integer | not null
`num_guests` | integer | not null
`num_beds` | integer | not null
`num_baths` | integer | not null
`img_url` | string |
`description` | text | 
`city` | string | not null, index
`address` | string | not null, index, unique
`lat` | decimal | not null
`lng` | decimal | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `host_id` points to `user`
* index on `city`
* index on `address` unique: true

## `amenities`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`type` | string | not null
`img_url` | string | not null

## `booking_features`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | integer | not null, foreign key
`amenity_id` | integer | not null, foreign key
* `spot_id` points to `spot`
* `amenity_id` points to `amenity`

## `bookings`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | integer | not null, foreign key
`guest_id` | integer | not null, foreign key
`host_id` | integer | not null, foreign key
`check_in` | datetime | not null
`check_out` | datetime | not null
`num_guests` | integer | not null
`total_rate` | integer | not null
`status` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `spot_id` points to `spot`
* `guest_id` points to `user`
* `host_id` points to `user`

## `reviews`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | integer | not null, foreign key
`guest_id` | integer | not null, foreign key
`body` | text | not null
`rating` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `spot_id` points to `spot`
* `guest_id` points to `user`


## `photos`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`spot_id` | string | not null
`img_url` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `spot_id` points to `spot`


## `messages`
column_name | data_type | details
--- | --- | ---
`id` | integer | not null, primary key
`booking_id` | integer | not null, foreign key
`sender_id` | integer | not null, foreign key
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `booking_id` points to `booking`
* `sender_id` points to `user`


