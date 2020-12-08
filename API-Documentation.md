_This page is stil being built_

### /api/ [GET]
list of all other requests, useful for exploration
```
GET {{url}}/api/
```
```
{
    "user": "{{url}}/api/product/",
    "product": "{{url}}/api/user/",
    "location": "{{url}}/api/location/"
}
```
## User Calls
### /api/user/ [GET]
list of all users
```
GET {{url}}/api/user/
```
```
[
    ...
    {
    "id": 1,
    "email": "tunaTugcu@bazaar.com",
    "first_name": "Tuna",
    "last_name": "Tuğcu",
    "date_joined": "2020-11-18T12:49:51Z",
    "last_login": "2020-11-23T07:51:49Z",
    "user_type": 2,
    "bazaar_point": 0
    },
    ...
]
```

### /api/user/\<id\>/ [GET]
detailed description of the specified user
```
GET {{url}}/api/user/<id>/
```
```
{
    "id": 1,
    "email": "tunaTugcu@bazaar.com",
    "first_name": "Tuna",
    "last_name": "Tuğcu",
    "date_joined": "2020-11-18T12:49:51Z",
    "last_login": "2020-11-23T07:51:49Z",
    "user_type": 2,
    "bazaar_point": 0
}
```

### /api/user/profile/ [GET]
detailed description user, specified via token
```
GET {{url}}/api/user/profile/
```
```
{
    "id": 1,
    "email": "tunaTugcu@bazaar.com",
    "first_name": "Tuna",
    "last_name": "Tuğcu",
    "date_joined": "2020-11-18T12:49:51Z",
    "last_login": "2020-11-23T07:51:49Z",
    "user_type": 2,
    "bazaar_point": 0
}
```

### /api/user/login/ [POST]
login request that returns the user and the token
* requires "username", "password" to authenticate
* returns 400 if failed

returns 200 and "token", "user_id" as JSON
### /api/user/signup/ [POST]
signup request which sends an email to activate the user later
* requires "username", "password", "user_type"
* returns 400 if requirements not satisfied
* returns 201 if succesful, sends mail to the given email

### /api/user/activate/\<uidb64\>/ [GET]
account activation link for the specified user
* returns 200 if verification complete
* returns 400 if there has been a problem with a json body explaining the problem, ie: {"message": "user is already verified"}

## Product Calls
###  /api/product/ [GET]
list of all products
```
GET {{url}}/api/product/
```
```
[
    ...
    {
        "id": 3,
        "name": "Iphone XS 64GB",
        "brand": "Apple",
        "labels": ["10% off"],
        "categories": ["Electronics"],
        "price": 11211.52,
        "stock": 48,
        "sell_counter": 0,
        "rating": 0.0,
        "vendor": 2
    },
    ...
]
```
###  /api/product/\<id\>/
detailed information of the specified product
```
GET {{url}}/api/product/<id>/ [GET]
```
```
{
    "id":"...",
    "name":"...",
    "brand":"...",
    "labels":[
        "..."
    ],
    "categories":[
        "..."
    ],
    "price":"...",
    "stock":"...",
    "sell_counter":"...",
    "rating":"...",
    "vendor":"...",
    "picture":"...",
}
```
## Product List Calls
### /api/user/<user_id>/lists/ [GET]
lists of the given user
* returns the **public** lists of the user
* returns both **public** and **private** lists, if the given user is the one logged in

### /api/user/<user_id>/list/\<list_id\>/ [GET, PUT]
specified list of the given user
* returns 400 if list is **private** and given user is not logged in
* PUT allows to edit the name of given list

### /api/user/<user_id>/cart/ [GET]
cart of the given user
* user must be logged in

### /api/user/<user_id>/cart/edit/ [GET]
add/remove product to/from the cart
* user must be logged in

### /api/user/<user_id>/alert_list/ [GET]
alert_list of the given user
* user must be logged in
* to be able to add products to the alerted_list, one needs to use **/api/user/\<user_id\>/list/<list_id>/edit/**

### /api/user/\<user_id\>/list/<list_id>/edit/ [POST,DELETE]
adds/removes product from the given list
* user must be logged in

## Location Calls
###/api/location/byuser/ [GET]
```
GET {{url}}/api/location/byuser/ 
```
```

```
## Comment Calls
###/api/product/comment/<id>/ [GET]
list of all comments of a product
id = product id
```
GET {{url}}/api/product/comment/<id>/
```
####Response
```
[
    {
        "id": 1,
        "timestamp": "2020-12-07T02:34:29.373809Z",
        "body": "my comment updated again and again",
        "rating": 2,
        "is_anonymous": true,
        "customer": null,
        "product": 9
    },
    {
        "id": 28,
        "timestamp": "2020-12-07T06:34:28.693269Z",
        "body": "my comment 4",
        "rating": 3,
        "is_anonymous": false,
        "customer": 28,
        "product": 9,
        "email": "rajah.faolan@extraale.com",
        "first_name": "",
        "last_name": "",
        "date_joined": "2020-11-26T14:36:15.093169Z",
        "last_login": "2020-11-26T14:45:13.455166Z",
        "user_type": 1,
        "bazaar_point": 0
    }
]
```
###/api/product/comment/<pid>/<uid>/ [GET]
user's comment if available
pid = product id
uid = user id
```
GET {{url}}/api/product/comment/<pid>/<uid>/
```
####Response
```
[
    {
        "id": 4,
        "timestamp": "2020-12-07T06:34:28.693269Z",
        "body": "my comment 4",
        "rating": 3,
        "is_anonymous": false,
        "customer": 28,
        "product": 9
    }
]
```
###/api/product/comment/ [POST]
You should check whether user has a comment on that product.
If user has a comment on that product, use put request to update it.
Rating shouldn't be null.
```
POST {{url}}/api/product/comment/
```
####Body
```
{
    "body": "my comment 4",
    "rating": 3,
    "customer": 28,
    "is_anonymous": false,
    "product": 9
}
```