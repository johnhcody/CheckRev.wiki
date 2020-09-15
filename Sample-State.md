## Here is the sample state for the ChevRev Application


```
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "El Cantina Mexican Restaurant",
        category: "Restaurant",
        city: "San Francisco",
        state: "California",
        zipcode: 94061,
        owner_id: 11,
        reviewerIds: [6, 7, 12],
        amenitiesId: [3, 5, 2],
        highlightsId: [1, 4, 8],
        servicesId: [6, 7, 9],
        ratingAvg: 4.33
      },
      2: {
        id: 2,
        name: "JHC Landcscaping Service",
        category: "Landscaping",
        city: "Boston",
        state: "Massachusetts",
        zipcode: 02101,
        owner_id: 34,
        reviewerIds: [5, 6, 19],
        amenitiesId: [1, 2, 12],
        highlightsId: [4, 6, 11],
        servicesId: [4, 9]
        ratingAvg: 4.25
      }
    },
    users: {
      1: {
        id: 1,
        first_name: "Bill",
        last_name: "Simmons",
        email: "bsimmons@gmail.com",  
        zipcode: 02347,
        birthdate: 09/07/1984,
        savedBusinessIds: [1, 3],
        reviewsIds: [1, 2]        
      },
      2: {
        id: 2,
        first_name: "Roger",
        last_name: "Jones",
        email: "rog.jones@gmail.com",  
        zipcode: 02561,
        birthdate: 12/11/1992,
        savedBusinessIds: [2, 5],
        reviewsIds: [6, 12, 14]        
      }
    },
    reviews: {
      1: {
        id: 1,
        reviewerId: 3,
        businessId: 4,
        body: "The homemade pasta is amazing! Also very fairly priced",  
        rating: 5,
        imageURL: "<image_url>",
        imageName: "spaghetti"        
      },
      2: {
        id: 2,
        reviewerId: 4,
        businessId: 12,
        body: "Timely and Professional Service! Would highly recommend!",  
        rating: 5,
        imageURL: "<image_url>",
        imageName: "spaghetti"        
      },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    signUp: ["Zipcode cannot be blank", "First Name Field cannot be blank", "Last Name cannot be blank", "Email cannot be blank"]
    reviewForm: ["Review cannot be submitted if the body is blank"],
    businessSubmitForm: ["Business Nam cannot be blank", "City cannot be blank", "State cannot be blank", "Zipcode cannot be blank", "Category cannot be blank"]
  },
  session: { currentUserId: 15 }
}
```