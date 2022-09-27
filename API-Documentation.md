# Business
## Get all business
Return all business
* Require Authentication: false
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
            "1": {
                "id": 1,
                "ownerId": 1,
                "name": "Panda House",
                "email": "pandahouse@gmail.com",
                "website":"www.pandahouse.com",
                "open":"12pm",
                "close":"9pm",
                "phone":"5207864673",
                "address":"892 Broadway Ave",
                "city": "Mesa",
                "state": "AZ",
                "country": "United States",
                "zipcode": 850719,
                "description": "This is a great place for panda lovers and food lovers!",
                "priceRange": 3
            },
            "2": {
                "id": 2,
                "ownerId": 2,
                "name": "Micky House",
                "email": "mickyhouse@gmail.com",
                "website":"www.mickyhouse.com",
                "open":"10pm",
                "close":"8pm",
                "phone":"4207823694",
                "address":"712 Dobson Rd",
                "city": "Chandler",
                "state": "AZ",
                "country": "United States",
                "zipcode": 815097,
                "description": "This is a great place for micky lovers and food lovers!",
                "priceRange": 2
            }
        }
    ```

## Get all business of current user
Return all business of current user
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/businesses/current
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
      {
            "1": {
                "id": 1,
                "ownerId": 1,
                "name": "Panda House",
                "email": "pandahouse@gmail.com",
                "website":"www.pandahouse.com",
                "open":"12pm",
                "close":"9pm",
                "phone":"5207864673",
                "address":"892 Broadway Ave",
                "city": "Mesa",
                "state": "AZ",
                "country": "United States",
                "zipcode": 850719,
                "description": "This is a great place for panda lovers and food lovers!",
                "priceRange": 3
            }
      ```
## Get details of a business from an id
Return the details of a business by id
* Require Authentication: false
* Request
  * Method: GET
  * URL: api/businesses/:businessId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
      {
            "1": {
                "id": 1,
                "ownerId": 1,
                "name": "Panda House",
                "email": "pandahouse@gmail.com",
                "website":"www.pandahouse.com",
                "open":"12pm",
                "close":"9pm",
                "phone":"5207864673",
                "address":"892 Broadway Ave",
                "city": "Mesa",
                "state": "AZ",
                "country": "United States",
                "zipcode": 850719,
                "description": "This is a great place for panda lovers and food lovers!",
                "priceRange": 3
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

## Create a business
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/projects
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "name": "App Academy Cafe",
      "email": "aacafe@gmail.com",
      "website":"www.aacafe.com",
      "open":"3pm",
      "close":"2am",
      "phone":"6204859789",
      "address": "893 AA Rd",
      "city": "San Francisco",
      "state": "California",
      "country": "United State",
      "zipcode": 356987,
      "description": "Have some rest here, developers!",
      "priceRange": 1,
    }
  ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
    {
      "id":3,
      "ownerId":1,
      "name": "App Academy Cafe",
      "email": "aacafe@gmail.com",
      "website":"www.aacafe.com",
      "open":"3pm",
      "close":"2am",
      "phone":"6204859789",
      "address": "893 AA Rd",
      "city": "San Francisco",
      "state": "California",
      "country": "United State",
      "zipcode": 356987,
      "description": "Have some rest here, developers!",
      "priceRange": 1,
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
        "open": "Open time is required",
        "close": "Close time is required",
        "address": "Address is required",
        "city": "City is required",
        "state": "State is required",
        "zipcode": "Zipcode is required",
        "description": "Description must be less than 2000 characters"
      }
    }
    ```
### Update a business
Updates and returns an existing project
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/businesses/:businessId
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "name": "Panda House Yah!",
      "website": "www.pandahouseyah.com"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
          {
                "id": 1,
                "ownerId": 1,
                "name": "Panda House",
                "email": "pandahouse@gmail.com",
                "website":"www.pandahouse.com",
                "open":"12pm",
                "close":"9pm",
                "phone":"5207864673",
                "address":"892 Broadway Ave",
                "city": "Mesa",
                "state": "AZ",
                "country": "United States",
                "zipcode": 850719,
                "description": "This is a great place for panda lovers and food lovers!",
                "priceRange": 3
            }
    }
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
          {
            "statusCode":404,
            "errors":{
                "name": "Name is required",
                "email": "Email is required",
                "website":"Website is required",
                "open":"Open time is required",
                "close":"Close time is required",
                "phone":"Phone number is required",
                "address":"Address is required",
                "city": "City is required",
                "state": "State is required",
                "country": "Country is required",
                "zipcode": "Zipcode is required",
                "description": "Description is required",
                "priceRange": "PriceRance is required",
            }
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


### Delete a business

Delete an existing business.

* Request
  * Method: DELETE
  * URL: /api/businesses/:businessId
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
# Review
## Get all reviews of a business
## Get all reviews of the current user
## Create a review
## Update a review
## Delete a review