# CheckRev MVP

CheckRev is a Yelp clone which allows user to search, view and review restaurants and other businesses based on location.

## 1. Hosting on Heroku (9/14/2020)

## 2. Account Creation and User Authentification (9/16/2020)
* User Log In/Log Out functionality
* Sign Up. Users can sign up for application with email, password, first name and last name.
* Sign In Page. Users are prompted for email and password.
* Logged In Users can review businesses and see reviews, logged out users can see a business page along with the reviews associated with that business.
* Guest/Demo Log In

## 3. Business Page (9/18/2020)
* User has ability to create a business and provide details (name, address, highlights, services, amenities, etc.) of the business which will create a new business page.
* If a business exists with no associated owner, a user can claim the business.  A review process will take place by the CheckRev Team and an email will be sent to the user.
* Hours & Location.  A User can view the hours and location of a business.
* Edit.  A Logged-In User can suggest edits that will be reviewed by CheckRev Team.  A User must select if it is their business, and is prompted to fill out a form which has inputs for the Business name, Address 1, Address 2, City, State, ZIP, Phone, Web Address, Menu Web Address, Category, Hours.  The User can also indicate if the business is closed or moved, if it is inside of a Mall or Airport, or if this is a duplicate business.  There is also a `textarea` which gives the user the opportunity to provide additional context.
* Photos.  A Logged-In user can upload a photo.  Photos are displayed as a carousel on the restaurant page.  A Logged-Out user can see photos.
* Ratings.  A user can see the ratings (in the form of stars).  (Only logged-in users can give a rating through the review form).
* Share.  A user can share a business on facebook or twitter, or copy the link of the business page.
* Information.  A user (logged-in or logged-out) can see the business website, phone number, get directions (linked to map feature)
* Ask the Community.  A logged-in user can ask a question about the business which can be answered by other users (including the business owner).  A logged-out user can see the questions and responses.

## 4. Search/Filters (9/21/2020)
* Users can search for a business (either a restaurant or professional services) by name, and will filter by location.  Additionally, the user can further filter by category, price, features, or distance.
* Popular Business Categories will be displayed and linked under the search bar (Restaurant, Home Services, Professional Services
* Filters will be displayed in a sidebar.
* Upon submitting a search, results or displayed in a list format, each linking to the business page and displaying a photo, the business name, average rating (as a star format), price (represented in dollar signs), business type, business category, 3 amenities (represented with icons), and the first review).

## 5. Reviews/Ratings (9/23.2020)
* Logged In Users can review and rate businesses which display on the business page upon submission.
* Logged Out users will be able to rate and type on the form, but on submit will be prompted to log in.
* Users will select a rating of 1-5 Stars and then submit a form which includes the body of the review.
* The body of the review should be between 100 - 1,000 characters.
* Reviews will have a link to Content Guidelines which will have a modal that outlines expectations of the review.

## 6. Map (9/24/2020)
* Users can view the location of the business on a map in the Hours & Location Section.
* Users can zoom in and zoom out.
* Users can get directions to the business by inputting a start address.
* Users can use Google Street View.

## 7. Bonus (9/24/2020)
* Users can send a message to the business owner.

## 8. Production README (9/25/2020)