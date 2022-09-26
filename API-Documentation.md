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
## Create a business
## Update a business
## Delete a business
# Review
## Get all reviews of a business
## Get all reviews of the current user
## Create a review
## Update a review
## Delete a review