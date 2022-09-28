## Businesses 

### Get all businesses

Returns all the businesses
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/businesses
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "businesses": {
          "1":{
            "id": 1,
            "ownerId":1,
            "name": "Example 1",
            "phone": "1231231234",
            "description": "This place has stuff to eat",
            "email": "business!@gmail.com",
            "address": "10000 East Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "090909",
            "country": "United States"
            "images": "image.url"
          }
        }
    }
    ```


### Get details of a specific business

Returns the details of a business specified by its id
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/business/:businessId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
            "id": 1,
            "ownerId":1,
            "name": "Example 1",
            "phone": "1231231234",
            "description": "This place has stuff to eat",
            "email": "business!@gmail.com",
            "address": "10000 East Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "090909",
            "country": "United States"
            "images": "image.url"
          }
    ```
* Error response: Couldn't find a business with the specified id

* Status Code: 404

    * Headers:

    * Content-Type: application/json
    * Body:
      ```json
      {
        "message": "Business couldn't be found",
        "statusCode": 404
      }
      ```

### Create a Business

Creates and returns a new Business
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/businesses
  * Headers: 
    * Content-Type: application/json
  * Body: 
  ```json
          {
            "name": "Example 2",
            "phone": "28798338",
            "description": "This place has stuff to eat too",
            "email": "business11!@gmail.com",
            "address": "10000 West Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "91102",
            "country": "United States"
            "images": "image.url"
          }
  ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
          {
            "id": 2,
            "ownerId":2,
            "name": "Example 2",
            "phone": "28798338",
            "description": "This place has stuff to eat too",
            "email": "business11!@gmail.com",
            "address": "10000 West Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "91102",
            "country": "United States"
            "images": "image.url"
          }
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
           "name": "Example 2",
            "phone": "28798338",
            "email": "business11!@gmail.com",
            "address": "Valid address is required",
            "description": "Description must be less than 500 characters"
      }
    }
    ```

### Edit an existing Business
Updates and returns an existing business
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/businesses/:businessId
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
      {
            "name": "Example 2 EDITED",
            "phone": "28798338EDITED",
            "description": "This place has stuff to eat too",
            "email": "business11!@gmail.com",
            "address": "10000 West Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "91102",
            "country": "United States"
            "images": "image.url"
          }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
        {
            "id": 2,
            "ownerId":2,
            "name": "Example 2 EDITED",
            "phone": "28798338EDITED",
            "description": "This place has stuff to eat too",
            "email": "business11!@gmail.com",
            "address": "10000 West Ave",
            "city": "Los Angeles",
            "state": "CA",
            "zipcode": "91102",
            "country": "United States"
            "images": "image.url"
          
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
          "errors": {
        "name": "Name is required",
           "name": "Example 2",
            "phone": "28798338",
            "email": "business11!@gmail.com",
            "address": "Valid address is required",
            "description": "Description must be less than 500 characters"
      }
    }
    ```
* Error response: Couldn't find a Project with the specified id

* Status Code: 404

    * Headers:

    * Content-Type: application/json
    * Body:
      ```json
      {
        "message": "Business couldn't be found",
        "statusCode": 404
      }
      ```


### Deletes an existing Business  
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/businesses/:businessId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```
* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```
## Reviews 

### Get all reviews of a business 

Returns all the reviews of a specific business 
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/businesses/:businessId/reviews
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "reviews": {
          "1":{
            "id": 1,
            "user_id":1,
            "business_id": "1",
            "review": "this place sucked, the food was cold and the service took forever",
            "rating": "1",
          }
        }
    }
    ```


### Get reviews of a current user business

Returns the details of a business specified by its id
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/reviews/user
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        "1":{
            "id": 1,
            "user_id":1,
            "business_id": "1",
            "review": "this place sucked, the food was cold and the service took forever",
            "rating": "1",
          }
    ```
* Error response: Couldn't find a Reviews with the specified id

* Status Code: 404

    * Headers:

    * Content-Type: application/json
    * Body:
      ```json
      {
        "message": "Review for user couldn't be found",
        "statusCode": 404
      }
      ```

### Create a Review

Creates and returns a new review
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/businesses/:businessId/reviews
  * Headers: 
    * Content-Type: application/json
  * Body: 
  ```json
         {
            "review": "this place sucked, the food was cold and the service took forever",
            "rating": "1",
          }
  ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
          {
           "id": 2,
           "user_id":1,
           "business_id": "1",
           "review": "this place sucked, the food was cold and the service took forever",
           "rating": "1",
          }
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
            "review": "Review can not be more than 500 characters",
            "rating": "Rating must be between 1-5",
          }
   
      }
    }
    ```

### Edit an existing review
Updates and returns an existing review
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/review/:reviewId
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
        {
           "review": "this place suckedEDITED, the food was cold and the service took forever",
           "rating": "1",
          }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
          {
           "id": 2,
           "user_id":1,
           "business_id": "1",
           "review": "this place suckedEDITED, the food was cold and the service took forever",
           "rating": "1",
          }
          
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
         "errors": {
            "review": "Review can not be more than 500 characters",
            "rating": "Rating must be between 1-5",
          }
    }
    ```
* Error response: Couldn't find a review with the specified id

* Status Code: 404

    * Headers:

    * Content-Type: application/json
    * Body:
      ```json
      {
        "message": "Review couldn't be found",
        "statusCode": 404
      }
      ```


### Deletes an existing Review  
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/reviews/:reviewId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```
* Error response: Couldn't find a review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```