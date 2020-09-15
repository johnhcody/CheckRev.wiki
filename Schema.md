## Users Table

| Field            | Datatype | Details                          | Other       |
|------------------|----------|----------------------------------|-------------|
| id               | integer  | index, null: false, unique: true | Primary Key |
| first_name       | string   | null: false                      |             |
| last_name        | string   | null: false                      |             |
| email            | string   | index, null: false, unique: true |             |
| password_digest  | string   | null: false                      |             |
| session_token    | string   | index, null: false, unique: true |             |
| zipcode          | integer  | null: false                      |             |
| birthdate        | datetime |                                  |             |
| saved_businesses | integer  |                                  | Foreign Key |
| created_at       | datetime | index                            |             |
| updated_at       | datetime | index                            |             |


* A `user` can have many `reviews` through `reviewer_id`
* A `user` can have many `businesses` through `owner_id`

## Business Table

| Field         | Datatype | Details     | Other       |
|---------------|----------|-------------|-------------|
| id            | integer  |             | Primary Key |
| name          | string   | null: false |             |
| city          | string   | null: false |             |
| state         | string   | null: false |             |
| zipcode       | integer  | null: false |             |
| owner_id      | string   |             | Foreign Key |
| category      | string   | null: false |             |
| ratingAvg     | integer  |             |             |
| created_at    | datetime |             |             |
| updated_at    | datetime |             |             |


* A `business` can belong to a `user` through `owner_id`
* A `business` can have many `reviews` through `business_id`
* A `business` can have many `highlights` as `features`
* A `business` can have many `amenities` as `features`
* A `business` can have many `services` as `features`

## Reviews Table

| Field           | Datatype | Details                          | Other       |
|-----------------|----------|----------------------------------|-------------|
| id              | integer  |                                  | Primary Key |
| reviewer_id     | integer  | index, null: false, unique: true | Foreign Key |
| business_id     | integer  | index, null: false, unique: true | Foreign Key |
| body            | text     | null: false                      |             |
| rating          | integer  | null: false                      |             |
| image           | binary   |                                  |             |
| image_file_name | string   |                                  |             |
| created_at      | datetime |                                  |             |
| updated_at      | datetime | index                            |             |


* A `review` will belong to a `user` through `reviewer_id`
* A `review` will belong to a `business` through `business_id`

## Features Table

| Field                | Datatype | Details | Other       |
|----------------------|----------|---------|-------------|
| id                   | integer  |         | Primary Key |
| delivery_offered     | boolean  |         |             |
| dogs_allowed         | boolean  |         |             |
| accepts_credit_cards | boolean  |         |             |
| outdoor_seating      | boolean  |         |             |
| contact_free_service | boolean  |         |             |
| curbside_pickup      | boolean  |         |             |

* The class `Feature` will inherit from `ApplicationRecord` and will be user under the alias of `featurable` as a polymorphic association.

