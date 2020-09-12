## Users Table

| Field            | Datatype | Details                          | Other       |
|------------------|----------|----------------------------------|-------------|
| user_id          | integer  | index, null: false, unique: true | Primary Key |
| first_name       | string   | null: false                      |             |
| last_name        | string   | null: false                      |             |
| email            | string   | index, null: false, unique: true |             |
| password_digest  | string   | null: false                      |             |
| session_token    | string   | index, null: false, unique: true |             |
| zipcode          | string   | null: false                      |             |
| birthdate        | datetime |                                  |             |
| saved_businesses | integer  |                                  | Foreign Key |
| created_at       | datetime | index                            |             |

A `user` can have many `reviews` through `reviewer_id`
A `user` can have many `businesses` through `owner_id`

## Business Table

| Field         | Datatype | Details     | Other       |
|---------------|----------|-------------|-------------|
| business_id   | integer  |             | Primary Key |
| name          | string   | null: false |             |
| owner_id      | string   |             | Foreign Key |
| category      | string   | null: false |             |
| highlights_id | integer  |             | Foreign Key |
| services_id   | integer  |             | Foreign Key |
| amenities_id  | integer  |             | Foreign Key |
| created_at    | datetime |             |             |

A `business` can belong to a `user` through `owner_id`
A `business` can have many `reviews` through `business_id`

## Reviews Table

| Field           | Datatype | Details                          | Other       |
|-----------------|----------|----------------------------------|-------------|
| review_id       | integer  |                                  | Primary Key |
| reviewer_id     | integer  | index, null: false, unique: true | Foreign Key |
| business_id     | integer  | index, null: false, unique: true | Foreign Key |
| body            | text     | null: false                      |             |
| image           | binary   |                                  |             |
| image_file_name | string   |                                  |             |
| created_at      | datetime |                                  |             |

A `review` will belong to a `user` through `reviewer_id`
A `review` will belong to a `business` through `business_id`


