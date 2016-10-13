GET user
example:
request GET /user
[
  {
    "username": "usertest",
    "email": "usertest@gmail.com",
    "firstName": "User",
    "lastName": "Test",
    "createdAt": "2016-10-11T12:47:25.315Z",
    "updatedAt": "2016-10-11T12:47:25.315Z",
    "id": "57fcdf5dbfc737f70d7f8222"
  }
]

GET user/id
example:
request GET/57fcdf5dbfc737f70d7f8222
result:
  {
    "username": "usertest",
    "email": "usertest@gmail.com",
    "firstName": "User",
    "lastName": "Test",
    "createdAt": "2016-10-11T12:47:25.315Z",
    "updatedAt": "2016-10-11T12:47:25.315Z",
    "id": "57fcdf5dbfc737f70d7f8222"
  }

POST user/

example
request POST /user
body request 
  {
    "username": "usertest",
    "email": "usertest@gmail.com",
    "firstName": "User",
    "lastName": "Test"
  }
response
  {
    "username": "usertest",
    "email": "usertest@gmail.com",
    "firstName": "User",
    "lastName": "Test",
    "createdAt": "2016-10-11T12:47:25.315Z",
    "updatedAt": "2016-10-11T12:47:25.315Z",
    "id": "57fcdf5dbfc737f70d7f8222"
  }

PUT user/userId
request: PUT user/57fcdf5dbfc737f70d7f8222
body:
  {
    "firstName": "User",
    "lastName": "Test Updated"
  }
response:
  {
    "username": "usertest",
    "email": "usertest@gmail.com",
    "firstName": "User",
    "lastName": "Test Updated",
    "createdAt": "2016-10-11T12:47:25.315Z",
    "updatedAt": "2016-10-11T12:47:25.315Z",
    "id": "57fcdf5dbfc737f70d7f8222"
  }

DELETE user/userId
request DELETE user/57fcdf5dbfc737f70d7f8222

response:
Success
