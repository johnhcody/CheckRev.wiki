* `Root`
  * `App`
    * `NavBar`
    * Main Components Below.  They will dynamically be displayed in between `NavBar` and `Footer`
    * `Footer`

***
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/search`
  * `BusinessIndex`
    * `BusinessIndexItem`
      * `BusinessRating`
      * `BusinessHighlightSnippet`
      * `BusinessPhoto`
* `/businesses/:businessId`
  * `BusinessShow`
    * `BusinessPhotosBanner`
      * `BusinessPhotosModal`
    * `BusinessRating`
    * `BusinessContactInfo`
    * `BusinessHoursAndLocation`
      * `Map`
      * `BusinessHours`
    * `BusinessAmenities`
    * `BusinessAbout`
    * `BusinessReviewsIndex`
      * `BusinessReview`
* `/businesses/:businessId/review-new`
  * `ReviewForm`
    * `ReviewRating`
    * `ReviewBody`
* `/businesses/:reviewId/review-edit`
  * `ReviewForm`
    * `ReviewRating`
    * `ReviewBody`


