## Requirements
-   Create a client library that can connect to companyxyz.com’s REST API
-   Library must be compatible with netstandard2.1 or netcoreapp3.1
-   The base URL for the API changes for each of their different environments (eg https://stage.api.companyxyz.com and https://api.companyxyz.com)
-   Each endpoint has the typical `GET`, `POST`, `PUT` and `DELETE` methods
-   The path for each endpoint is /[object-name]
-   There are many different object types (eg users, groups, companies, etc)
-   All requests and responses are in JSON
-   All requests require basic http authentication
-   All valid requests respond with a `2XX` status code
-   All invalid requests respond with a `4XX` status code
    
## Considerations
-   We only need to implement the `users` endpoint but will need to support all the other object types in the future
-   We will specify the base URL in an environment variable in the application that uses this client library
-   We would like to configure the library via ServiceCollection and inject the client where necessary
-   Since the client will be used in a multi-user environment each request must be supplied with the correct credentials (ie credentials can’t be global)
-   Since this is an external service mocking the API and writing some tests for it would be nice

## Users API
### Get Users
#### Request

`GET /users`

#### Response
```
[
  {
    "id": 1,
    "first_name": "Hart",
    "last_name": "Ivery",
    "email": "hivery0@businesswire.com"
  },
  {
    "id": 2,
    "first_name": "Ricoriki",
    "last_name": "Karpinski",
    "email": "rkarpinski1@yellowbook.com"
  }
]
```
### Get Single User
#### Request

`GET /users/1`

#### Response
```
{
  "id": 1,
  "first_name": "Hart",
  "last_name": "Ivery",
  "email": "hivery0@businesswire.com"
}
```

### Create User
#### Request
```
POST /users
{
  "first_name": "Hart",
  "last_name": "Ivery",
  "email": "hivery0@businesswire.com"
}
```
#### Response
```
{
  "id": 1,
  "first_name": "Hart",
  "last_name": "Ivery",
  "email": "hivery0@businesswire.com"
}
```

### Update User
#### Request
```
PUT /users/1
{
  "id": 1,
  "first_name": "Hart",
  "last_name": "Ivery",
  "email": "hivery1@businesswire.com"
}
```
#### Response
```
{
  "id": 1,
  "first_name": "Hart",
  "last_name": "Ivery",
  "email": "hivery1@businesswire.com"
}
```

### Delete User
#### Request

`DELETE /users/1`

#### Response

  
  

## Errors
For any 4XX error the response body will have the format
```
{
  "message": "some error message"
}
```