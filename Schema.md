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
| created_at      | datetime |                                  |             |
| updated_at      | datetime |                                  |             |

* A `review` will belong to a `user` through `reviewer_id`
* A `review` will belong to a `business` through `business_id`


## `amenities`

|          field          | datatype | details | other       |
|:-----------------------:|:--------:|---------|-------------|
| id                      | integer  |         | Primary Key |
| accepts_reservations    | boolean  |         |             |
| waitlist                | boolean  |         |             |
| cash_back               | boolean  |         |             |
| reservation             | boolean  |         |             |
| outdoor_seating         | boolean  |         |             |
| kid_friendly            | boolean  |         |             |
| wheelchair_accessible   | boolean  |         |             |
| coat_check              | boolean  |         |             |
| has_tv                  | boolean  |         |             |
| dogs_allowed            | boolean  |         |             |
| waiter_service          | boolean  |         |             |
| full_bar                | boolean  |         |             |
| beer_wine_only          | boolean  |         |             |
| happy_hour              | boolean  |         |             |
| breakfast               | boolean  |         |             |
| brunch                  | boolean  |         |             |
| dinner                  | boolean  |         |             |
| dj                      | boolean  |         |             |
| juke_box                | boolean  |         |             |
| karaoke                 | boolean  |         |             |
| live_music              | boolean  |         |             |
| free_wifi               | boolean  |         |             |
| paid_wifi               | boolean  |         |             |
| credit_card             | boolean  |         |             |
| cryptocurrency          | boolean  |         |             |
| apple_pay               | boolean  |         |             |
| android_pay             | boolean  |         |             |
| valet_parking           | boolean  |         |             |
| street_parking          | boolean  |         |             |
| private_parking         | boolean  |         |             |
| sells_gift_certificates | boolean  |         |             |
| request_quote           | boolean  |         |             |
| fast_response           | boolean  |         |             |
| military_discount       | boolean  |         |             |
| gender_neutral_bathroom | boolean  |         |             |
| open_to_all             | boolean  |         |             |

note: `amenities` will all have default value of `false` and can be changed to `true` upon user input which will trigger the text referenced in the `Seed Data` Wiki Page to appear with the review.


## `highlights`

|         field        | datatype | details | other       |
|:--------------------:|:--------:|---------|-------------|
|          id          |  integer |         | Primary Key |
|      great_value     |  boolean |         |             |
| professional_service |  boolean |         |             |
|   great_atmosphere   |  boolean |         |             |
|     locally_owned    |  boolean |         |             |
|     eco_friendly     |  boolean |         |             |
|   free_consultation  |  boolean |         |             |
|       efficient      |  boolean |         |             |
|        walk-in       |  boolean |         |             |
|  discounts_available |  boolean |         |             |

note: `highlight` will all have default value of `false` and can be changed to `true` upon user input which will trigger the text referenced in the `Seed Data` Wiki Page to appear on the business page.

## `business_highlights`

|     field    | datatype | details | other |
|:------------:|:--------:|---------|-------|
|  business_id |  integer |         |       |
| highlight_id |  integer |         |       |

note: `business_highlights` is a joins table enabling a many to many relationship between business and highlights.

## `business_amenities`

|    field    | datatype | details | other |
|:-----------:|:--------:|---------|-------|
| business_id |  integer |         |       |
| amenity_id  |  integer |         |       |

note: `business_amenities` is a joins table enabling a many to many relationship between business and amenities.

## `saved_businesses`

|    field    | datatype | details | other |
|:-----------:|:--------:|---------|-------|
| business_id |  integer |         |       |
|   user_id   |  integer |         |       |

note: `saved_businesses` is a joins table enabling a many to many relationship between businesses and owners.

