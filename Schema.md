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

| Field         | Datatype | Details            | Other       |
|---------------|----------|--------------------|-------------|
| id            | integer  |                    | Primary Key |
| name          | string   | null: false, index |             |
| address_1     | string   | null: false        |             |
| address_2     | string   | null: false        |             |
| city          | string   | null: false, index |             |
| state         | string   | null: false        |             |
| zipcode       | integer  | null: false        |             |
| logitude      | float    | null: false        |             |
| latitude      | float    | null: false        |             |
| web_address   | string   |                    |             |
| pricing_level | string   |                    |             |
| phone_number  | string   |                    |             |
| hours         | string   |                    |             |
| owner_id      | string   |                    | Foreign Key |
| category_id   | integer  | null: false        | Foreign Key |
| created_at    | datetime |                    |             |
| updated_at    | datetime |                    |             |

* A `business` can belong to an `owner` through `users`, `foreign_key: :owner_id`
* A `business` can belong to a `category` through `business_categories`, `foreign_key: :category_id`
* A `business` can have many `reviews` through `reviews`
* A `business` can have many `highlights` through `business_highlights`
* A `business` can have many `amenities` through `business_amenities`

## `reviews`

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
| updated_at      | datetime |                                  |             |


* A `review` will belong to a `user` through `reviewer_id`
* A `review` will belong to a `business` through `business_id`

## `features`

| Field                | Datatype | Details | Other       |
|----------------------|----------|---------|-------------|
| id                   | integer  |         | Primary Key |
| delivery_offered     | boolean  |         |             |
| dogs_allowed         | boolean  |         |             |
| accepts_credit_cards | boolean  |         |             |
| outdoor_seating      | boolean  |         |             |
| contact_free_service | boolean  |         |             |
| curbside_pickup      | boolean  |         |             |

## `business_categories`

| id |      description      |
|:--:|:---------------------:|
|  1 | Restaurant            |
|  2 | Home Services         |
|  3 | Professional Services |

## `highlights`

| id |       description       |
|:--:|:-----------------------:|
|  1 |       Great Value       |
|  2 |   Professional Service  |
|  3 |     Great Atmosphere    |
|  4 |      Locally Owned      |
|  5 |       Eco-Friendly      |
|  6 |     Free Consultation   |
|  7 |        Efficient        |
|  8 |     Offers Insurance    |
|  9 |     Walk-ins Welcome    |
| 10 |   Discounts Available   |
| 11 | Satisfaction Guaranteed |

## `business_highlights`

| business_id | highlight_id |
|:-----------:|:------------:|

note: `business_highlights` is a joins table enabling a many to many relationship between business and highlights.

## `features`

| id |        description       |
|:--:|:------------------------:|
|  1 | Reservations             |
|  2 | Waitlist                 |
|  3 | Cash Back                |
|  4 | Open Now                 |
|  5 | Takes Reservations       |
|  6 | Outdoor Seating          |
|  7 | Good for Kids            |
|  8 | Wheelchair Accessible    |
|  9 | Coat Check               |
| 10 | Has TV                   |
| 11 | Dogs Allowed             |
| 12 | Waiter Service           |
| 13 | Full Bar                 |
| 14 | Beer & Wine Only         |
| 15 | Good for Happy Hour      |
| 16 | Serves Breakfast         |
| 17 | Serves Brunch            |
| 18 | Serves Dinner            |
| 19 | DJ                       |
| 20 | Juke Box                 |
| 21 | Karaoke                  |
| 22 | Live Music               |
| 23 | Free Wifi                |
| 24 | Paid Wifi                |
| 25 | Accepts Credit Cards     |
| 26 | Accepts Cryptocurrency   |
| 27 | Accepts Apply Pay        |
| 28 | Accepts Android Pay      |
| 29 | Valet Parking            |
| 30 | Street Parking           |
| 31 | Private Lot              |
| 32 | Garage Parking           |
| 33 | Validated Parking        |
| 34 | Offering a Deal          |
| 35 | Sells Gift Certificates  |
| 36 | Request a Quote          |
| 37 | Fast-Responding          |
| 38 | Offers Military Discount |
| 39 | Gender Neutral Restrooms |
| 40 | Open to All              |

note: Only businesses with the category of `restaurant` will have access to `features` with an `id` between 1 and 22.  The rest of the `features` are available to all businesses, including restaurants.

## `business_amenities`

| business_id | features_id |
|:-----------:|:-----------:|

note: `business_amenities` is a joins table enabling a many to many relationship between business and highlights.


## `business_type`

| id |          description          |
|:--:|:-----------------------------:|
|  1 | Restaurant                    |
|  2 | Professional Services         |
|  3 | Accountants                   |
|  4 | Banks & Credit Unions         |
|  5 | Tax Services                  |
|  6 | Lawyers                       |
|  7 | Home Services                 |
|  8 | Financial Advising            |
|  9 | Local Services                |
| 10 | Life Coach                    |
| 11 | Insurance                     |
| 12 | Bookeepers                    |
| 13 | Investing                     |
| 14 | Business Consulting           |
| 15 | Payroll Services              |
| 16 | Employment Agencies           |
| 17 | Marketing                     |
| 18 | Web Design                    |
| 19 | Career Counseling             |
| 20 | Office Cleaning               |
| 21 | Auto Insurance                |
| 22 | Life Insurance                |
| 23 | Graphic Design                |
| 24 | Notaries                      |
| 25 | Home & Rental Insurance       |
| 26 | Internet Service Providers    |
| 27 | Printing Services             |
| 28 | Health & Medical              |
| 29 | Real Estate                   |
| 30 | Home Cleaning                 |
| 31 | Shipping Centers              |
| 32 | Signmaking                    |
| 33 | Video/Film Production         |
| 34 | Event Planning & Services     |
| 35 | SHopping                      |
| 36 | Personal Injury Law           |
| 37 | Estate Planning Law           |
| 38 | Advertising                   |
| 39 | Software Development          |
| 40 | Mortgage Lenders              |
| 41 | Divorce & Family Law          |
| 42 | Architects                    |
| 43 | Counseling & Mental Health    |
| 44 | IT Services & Computer Repair |
| 45 | Mortgage Brokers              |
| 46 | Business Law                  |
| 47 | Real Estate Law               |
| 48 | Carpet Cleaning               |
| 49 | Videographers                 |
| 50 | Automotive                    |
| 51 | Tax Law                       |
| 52 | Check Cashing/Pay-Day Loans   |
| 53 | Immigration Law               |
| 54 | General Litigation            |
| 55 | Wills, Trusts, & Probates     |
| 56 | Actives Life                  |
| 57 | Employment Law                |
| 58 | Legal Services                |
| 59 | Tenant & Eviction Law         |
| 60 | Security Services             |
| 61 | Mobile PHones                 |
| 62 | Photographers                 |
| 63 | DUI Law                       |
| 64 | Private Investigation         |
| 65 | Editorial Services            |
| 66 | Fitness & Instruction         |
| 67 | Arts & Entertainment          |
| 68 | Bankruptcy Law                |
| 69 | Auto Loan Providers           |
| 70 | Debt Relief Services          |
| 71 | Education                     |
| 72 | Security Systems              |
| 73 | Home Organization             |
| 74 | Interior Design               |
| 75 | Personal Assistants           |
| 76 | Property Management           |
| 77 | Real Estate Services          |
| 78 | Shredding Services            |
| 79 | Window Washing                |
| 80 | Contractors                   |
| 81 | Electronics                   |
| 82 | Home & Garden                 |
| 83 | Mediators                     |
| 84 | Public Relations              |
| 85 | Trainers                      |


## `restaurant_category`

| id |     description    |
|:--:|:------------------:|
|  1 | Sandwiches         |
|  2 | Nightlife          |
|  3 | Bars               |
|  4 | Breakfast & Brunch |
|  5 | Chinese            |
|  6 | Mexican            |
|  7 | Japanese           |
|  8 | American           |
|  9 | Pizza              |
| 10 | Coffee & Tea       |
| 11 | Italian            |
| 12 | Seafood            |
| 13 | Sushi              |
| 14 | Burgers            |
| 15 | Salad              |
| 16 | Delis              |
| 17 | Vietnamese         |
| 18 | Noodles            |
| 19 | Cocktail Bars      |
| 20 | Asian Fusion       |
| 21 | Fast Food          |
| 22 | Mediterranean      |
| 23 | Food Stands        |
| 24 | Thai               |
| 25 | Food Trucks        |
| 26 | Wine Bars          |
| 27 | Indian             |
| 28 | Bakeries           |
| 29 | Korean             |
| 30 | Desserts           |
| 31 | Latin American     |
| 32 | Barbeque           |
| 33 | Dim Sum            |
| 34 | Ramen              |
| 35 | Diners             |
| 36 | Middle Eastern     |
| 37 | Halal              |
| 38 | Bagels             |
| 39 | Gluten-Free        |
| 40 | Vegan              |
| 41 | Vegetarian         |
| 42 | Filipino           |
| 43 | Steakhouses        |
| 44 | Creperies          |
| 45 | Greek              |
| 46 | Poke               |
| 47 | Peruvian           |
| 48 | Pakistani          |
| 49 | Turkish            |
| 50 | Southern           |
| 51 | Szechuan           |
| 52 | Cajun/Creole       |
| 53 | Spanish            |
| 54 | Brazilian          |
| 55 | Buffets            |
| 56 | Burmese            |
| 57 | Taiwanese          |
| 58 | Caribbean          |
| 59 | Soul Food          |
| 60 | German             |

## `restaurant_description`

| restuarant_id | restaurant_category_id |
|:-------------:|:----------------------:|

note: `restaurant_description` is a joins table that enables a many-to-many relationship between the category of restaurant and the restaurant.