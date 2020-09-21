## `users`

| Field            | Datatype | Details                          | Other       |
|------------------|----------|----------------------------------|-------------|
| id               | integer  | index, null: false, unique: true | Primary Key |
| first_name       | string   | null: false                      |             |
| last_name        | string   | null: false                      |             |
| email            | string   | index, null: false, unique: true |             |
| password_digest  | string   | null: false                      |             |
| session_token    | string   | index, null: false, unique: true |             |
| zipcode          | integer  | null: false, index               |             |
| birthdate        | datetime |                                  |             |
| created_at       | datetime |                                  |             |
| updated_at       | datetime |                                  |             |

* A `user` can have many `reviews` through `reviewer_id`
* A `user` can have many `businesses` through `owner_id`
* A `user` can have many `saved_businesses` through `businesses`



## `businesses`

|       Field       | Datatype |       Details      |    Other    |
|:-----------------:|:--------:|:------------------:|:-----------:|
| id                | integer  |                    | Primary Key |
| name              | string   | null: false, index |             |
| address_1         | string   | null: false        |             |
| address_2         | string   | null: false        |             |
| city              | string   | null: false, index |             |
| state             | string   | null: false        |             |
| zipcode           | integer  | null: false        |             |
| longitude         | float    | null: false, index |             |
| latitude          | float    | null: false, index |             |
| web_address       | string   |                    |             |
| phone_number      | string   |                    |             |
| business_type     | string   |                    |             |
| business_category | string   |                    |             |
| owner_id          | integer  | index              | Foreign Key |
| hours_id          | integer  | index              | Foreign Key |
| created_at        | datetime |                    |             |
| updated_at        | datetime |                    |             |


* A `business` can belong to an `owner` through `users`, `foreign_key: :owner_id`
* A `business` can have many `reviews` through `reviews`
* A `business` can have many `highlights` through `business_highlights`
* A `business` can have many `amenities` through `business_amenities`
* A `business` can have one `business_type` and one `business_category` which can be referenced in the `Seed Data` Wiki Page


## `hours`

| field       | datatype | details | other       |
|-------------|----------|---------|-------------|
| id          | integer  |         | Primary Key |
| business_id | integer  | index   |             |
| sun_open    | time     |         |             |
| sun_close   | time     |         |             |
| mon_open    | time     |         |             |
| mon_close   | time     |         |             |
| tues_open   | time     |         |             |
| tues_close  | time     |         |             |
| wed_open    | time     |         |             |
| wed_close   | time     |         |             |
| thur_open   | time     |         |             |
| thur_close  | time     |         |             |
| fri_open    | time     |         |             |
| fri_close   | time     |         |             |
| sat_open    | time     |         |             |
| sat_close   | time     |         |             |
| notes       | string   |         |             |

note: A `user` will be prompted to input the hours upon creation of a `business`

## `reviews`

| Field           | Datatype | Details                          | Other       |
|-----------------|----------|----------------------------------|-------------|
| id              | integer  |                                  | Primary Key |
| reviewer_id     | integer  | null: false, index               | Foreign Key |
| business_id     | integer  | null: false, index               | Foreign Key |
| body            | text     | null: false                      |             |
| rating          | integer  | null: false                      |             |
| price_rating    | integer  | null: false                      |             |
| created_at      | datetime |                                  |             |
| updated_at      | datetime |                                  |             |

* A `review` will belong to a `user` through `reviewer_id`
* A `review` will belong to a `business` through `business_id`


## `amenities`

|          field          | datatype | details | other       |
|:-----------------------:|:--------:|---------|-------------|
| id                      | integer  |         | Primary Key |
| amenities_description   | string   |         |             |

note: `amenities` has options for the `amenities_description` field that can be referenced in the `Seed Data` Wiki Page to appear with the review.


## `highlights`

|            field        | datatype | details | other       |
|:-----------------------:|:--------:|---------|-------------|
| id                      | integer  |         | Primary Key |
| highlights_description  | string   |         |             |

note: `highlights` has options for the `amenities_description` field that can be referenced referenced in the `Seed Data` Wiki Page to appear on the business page.

## `business_highlights`

|     field    | datatype | details            | other       |
|:------------:|:--------:|--------------------|-------------|
|  business_id |  integer | null: false, index | Foreign Key |
| highlight_id |  integer | null: false, index | Foreign Key |

note: `business_highlights` is a joins table enabling a many to many relationship between business and highlights.

## `business_amenities`

|    field    | datatype | details            | other       |
|:-----------:|:--------:|--------------------|-------------|
| business_id |  integer | null: false, index | Foreign Key |
| amenity_id  |  integer | null: false, index | Foreign Key |

note: `business_amenities` is a joins table enabling a many to many relationship between business and amenities.

## `saved_businesses`

|    field    | datatype | details            | other       |
|:-----------:|:--------:|--------------------|-------------|
| business_id |  integer | null: false, index | Foreign Key |
|   user_id   |  integer | null: false, index | Foreign Key |

note: `saved_businesses` is a joins table enabling a many to many relationship between businesses and owners.

