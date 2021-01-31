### /api/ [GET]
list of all other requests, useful for exploration
```
GET {{url}}/api/
```
```
{
    "user": "{{url}}/api/user/",
    "customer": "{{url}}/api/user/customer/",
    "vendor": "{{url}}/api/user/vendor/",
    "product": "{{url}}/api/product/",
    "categories": "{{url}}/api/product/categories/"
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
HEADER "Authorization":"Token ..."
```
```
{
    "id": 1,
    "email": "tunaTugcu@bazaar.com",
    "first_name": "Tuna",
    "last_name": "Tuğcu",
    "date_joined": "2020-11-18T12:49:51Z",
    "last_login": "2020-12-08T13:22:35.477892Z",
    "user_type": 2,
    "bazaar_point": 0
}
```
### /api/user/profile/ [PUT]
detailed description user, specified via token
```
PUT {{url}}/api/user/profile/
HEADER "Authorization":"Token ..."
```
```
"field" : "value"
```
### /api/user/login/ [POST]
login request that returns the user and the token
* requires "username", "password" to authenticate
* returns 400 if failed
* returns 200 and "token", "user_id", "user_type" as JSON
```
POST {{url}}/api/user/login/
BODY:
{
    "username": "username",
    "password": "password"
}
```
```
{
    "token": "**TOKEN**",
    "user_id": id,
    "user_type": 2
}
```
### /api/user/resetpwmail/ [POST]
Sends reset password mail
* requires "username"
* returns 201 
```
POST {{url}}/api/user/resetpwmail/
BODY:
{
    "username": "username",
}
```
```
{
"message": "An mail has been sent to your email, please check it"
}
```
### /api/user/resetpw/ [POST]
new password will be set here
* requires "new_password"
* returns 400 if failed
* returns 201 
```
POST {{url}}/api/user/resetpw/
BODY:
{
    "new_password": "new_password",
}
```
```
{
     'status': 'success',
    'code': status.HTTP_200_OK,
    'message': 'Password updated successfully',
}
```
### /api/user/resetpwprofile/ [POST]
for users want to set new password from profile page
* requires "new_password"
* returns 400 if failed
* returns 201 
```
POST {{url}}/api/user/resetpwprofile/
BODY:
{
    "new_password": "new_password",
    "old_password" : "old_password",
    "user_id" : id(int)
}
```
```
{
     'status': 'success',
    'code': status.HTTP_200_OK,
    'message': 'Password updated successfully',
}
```
### /api/user/signup/ [POST]
signup request which sends an email to activate the user later
* requires "username", "password", "user_type"
* returns 400 if requirements not satisfied
* returns 201 if succesful, sends mail to the given email(username)
For customer signup body must be
```
POST {{url}}/api/user/signup/
BODY:
{
    "username": "username",
    "password": "password",
    "user_type": 1
}
```
For vendor signup body must be
```
POST {{url}}/api/user/signup/
BODY:
{
    "username": "username",
    "password": "password",
    "user_type": 2,
    "address_name" : "address_name",
    "address" : "address",
    "country" : "country1",
    "city" : "city1",
    "postal_code" : postal_code(integer),
    "longitude" : logitude(Float),
    "latitude" : latitude(Float),
}
```
```
{
    "message": "An mail has been sent to your email, please check it"
}
```
### /api/user/googleuser/ [POST]
signup and signin request for google users. Only customers can signup with google. Vendors should signup via signup API
* requires "username", "password"
* returns {"token": ["token is not valid"]} and 400 if token is not valid
* returns 400 if requirements not satisfied
* returns 201 if succesful  

```
POST {{url}}/api/user/googleuser/
BODY:
{
    "username": "username",
    "token" : "some_token",
    "first_name" : "first_name",
    "last_name" : "last_name"
}
```
If user not signed up before response will be 
```
{
    "id": id,
    "email": "email",
    "first_name": "first_name",
    "last_name": "last_name",
    "date_joined": "2020-12-24T17:51:26.160826Z",
    "last_login": null,
    "user_type": 1,
    "bazaar_point": 0,
    "company": ""
}
```
If user signed up before and tries to login response will be 
```
{
    "token": "some_token",
    "user_id": id,
    "user_type": 1
}
```
### /api/user/activate/\<uidb64\>/ [GET]
account activation link for the specified user
* returns 200 if verification complete
* returns 400 if there has been a problem with a json body explaining the problem, ie: {"message": "user is already verified"}
```
GET {{url}}/api/user/activate/{{uidb64}}/
```
```
{
    "message": "Your Account, username has been activated"
}
```

## Product Calls
###  /api/product/ [GET, POST]
**GET**:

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
        "category": {
            "name": "Electronics",
            "parent": "Categories",
            "id": 3
        },
        "price": 11211.52,
        "stock": 48,
        "sell_counter": 0,
        "rating": 0.0,
        "vendor": 2
    },
    ...
]
```
**POST**:

Create a product as a vendor
* picture is set to null by default, for now
* must be logged in as a vendor
* requires `"name", "brand", "price", "stock"` parameters to work, `"detail"` is available but not mandatory
* returns 201 if created succesfully
* returns 400 if failed
```
POST {{url}}/api/product/
HEADER "Authorization":"Token ..."
BODY:
{
    "name":"myproduct",
    "brand":"mybrand",
    "price":3.95,
    "stock":10000
}
```
```
{
    "id": 21,
    "name": "myproduct",
    "brand": "mybrand",
    "labels": [],
    "detail": "",
    "category": {
        "name": "Categories",
        "parent": "",
        "id":<int>
    },
    "price": 3.95,
    "stock": 10000,
    "sell_counter": 0,
    "rating": 0.0,
    "vendor": 31,
    "picture": null
}
```

###  /api/product/\<id\>/ [GET, DELETE]
**GET**:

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
    "category": {
    ...
    }
    "price":"...",
    "stock":"...",
    "sell_counter":"...",
    "rating":"...",
    "vendor":"...",
    "picture":"...",
}
```
***
**DELETE**:

deletes the product
* must be logged in as the owner of the product
```
DELETE{{url}}/api/product/<id>/
HEADER "Authorization":"Token ..."
```
```
{
    "message": "product id <id> deleted"
}
```

###  /api/product/vendor/\<id\>/ [GET]

list of all products of the vendor
```
GET {{url}}/api/product/vendor/2/
```
```
[
    ...
    {
        "id": 3,
        "name": "Iphone XS 64GB",
        "brand": "Apple",
        "labels": ["10% off"],
        "category": {
            "name":"Mobile Devices",
            "parent":"Electronics",
            "id": 44
        }
        "price": 11211.52,
        "stock": 48,
        "sell_counter": 0,
        "rating": 0.0,
        "vendor": 2
    },
    ...
]
```
### /api/product/search/<str:filter_type>/<str:sort_type>/ [POST]
* returns the list of products according to searched word
```
POST /api/product/search/<str:filter_type>/<str:sort_type>/
```
Filter Types:
```
"none" = No filter  
"prc=num1-num2" = returns searched products with prices between num1 and num2(Example "prc=100-200")  
"pr=num1" = returns searched products with rating equals to num1 or higher (Example "pr=3")  
"br=brand1" = returns searched products whose brands are brand1 (Example "br=Ibrahim-Textile")  
"ss=num1-num2" = returns searched products with stock numbers are between num1 and num2 (Example "ss=100-200")  

For multiple filters use "&" between queries (Example "prc=100-200&br=Nike")
"
```
Sort Types:
```
"none" = No sorting
"bs" = sorts products according to their sell counter. Best sellers on top
"mf" = sorts products according to their rating. Most Favorite on top
"pr_des" = sorts products according to their price in descending order
"pr_asc" = sorts products according to their price in ascending order
```
Example Usage
```
/api/product/search/prc=100-300&br=Spalding/bs/
```
```
HEADER "Authorization":"Token ..."  
BODY : 
{
   "searched" : "word"
}
```
```
{
  "product_list" : [
    {
        "id": 3,
        "name": "Iphone XS 64GB",
        "brand": "Apple",
        "labels": ["10% off"],
        "category": {
            "name": "Electronics",
            "parent": "Categories",
            "id": 3
        },
        "price": 11211.52,
        "stock": 48,
        "sell_counter": 0,
        "rating": 0.0,
        "vendor": 2
    },
    {
        some product
    },
   ]
}
```

###  /api/product/payment/ [GET, POST, PUT, DELETE]
**GET**:

List of credit cards saved

```
GET {{url}}/api/product/payment/ [GET]
```
```
HEADER "Authorization":"Token ..."
```
```
[
  {
         "id": 1,
        "owner_id": 1,
        "name_on_card" : "name surname",
        "card_name": "name",
        "card_id": "1234567812345678",
        "date_month": "12",
        "date_year": "23",
        "cvv": "123"
  },
  {
        "id": 2,
        "owner_id": 1,
        "name_on_card" : "name surname",
        "card_name": "name2",
        "card_id": "1234567812345678",
        "date_month": "12",
        "date_year": "23",
        "cvv": "123"
  }
]
```

**POST**
```
POST {{url}}/api/product/payment/ [POST]
```
```
BODY:
{
    "owner" : 1,
    "name_on_card" : "name surname",
    "card_name" : "name3",
    "card_id" : "1234567812345678",
    "date_month" : "12",
    "date_year" : "27",
    "cvv" : "123"
}
```
Response status HTTP_200_OK
```
{
    "owner" : 1,
    "name_on_card" : "name surname",
    "card_name" : "name3",
    "card_id" : "1234567812345678",
    "date_month" : "12",
    "date_year" : "27",
    "cvv" : "123"
}
```
**PUT**
```
PUT {{url}}/api/product/payment/ [PUT]
```
```
BODY:
{
    "owner" : 1,
    "name_on_card" : "name surname",
    "card_name" : "name3",
    "card_id" : "1234567812345678",
    "date_month" : "12",
    "date_year" : "23",
    "cvv" : "123"
}
```
Response status HTTP_200_OK
```
{
    "owner" : 1,
    "name_on_card" : "name surname",
    "card_name" : "name3",
    "card_id" : "1234567812345678",
    "date_month" : "11",
    "date_year" : "27",
    "cvv" : "143"
}
```
**DELETE**:

deletes the card
```
DELETE {{url}}/api/product/payment/ [DELETE]
```
```
BODY:
{
   "owner" : <user_id>(int),
   "id" : <id<(int)
}
```
Response status : 
```
{
"message": "An mail has been sent to your email, please check it"
}
```

### /api/product/order/ [GET, POST, PUT]
**GET:**
```
HEADER "Authorization":"Token ..."
```
Response:
```
[
    {
        "id": 1,
        "customer_id": 3,
        "timestamp": "2021-01-24T00:06:40.626017Z",
        "deliveries": [
            {
                "id": 1,
                "product_id": 2,
                "timestamp": "2021-01-24T00:06:40.642974Z",
                "delivery_time": "2021-01-24T00:06:40.642974Z",
                "current_status": 1,
                "order_id": 1,
                "customer_id": 3,
                "amount": 2,
                "location_id_id": 2,
                "vendor": 2,
                "delivery_address": {
                    "id": 2,
                    "address_name": "deneme",
                    "address": "abc",
                    "postal_code": 123,
                    "country": "abc",
                    "city": "abc",
                    "longitude": 0.0,
                    "latitude": 0.0,
                    "user_id": 3
                }
            }
        ]
    },
    {
    ...
    }
]
```
**POST:**
```
HEADER "Authorization":"Token ..."
```
BODY:
```
{
    "user_id" : 6,
    "location" : 3,
    "deliveries" : [
        {
           "product" : 3,
           "amount" : 2 
        },
        {
            "product" : 8,
            "amount" : 2
        }
    ]
}
```
Response:
```
[
    {
        "product": 2,
        "amount": 2,
        "timestamp": "2021-01-24T00:06:40.634956Z",
        "customer": 3,
        "order": 1,
        "delivery_time": "Not Yet Decided",
        "location_id": 2
    },
    {
        "product": 8,
        "amount": 2,
        "timestamp": "2021-01-22T17:08:35.592795Z",
        "customer": 6,
        "order": 12,
        "delivery_time": "Not Yet Decided",
        "location_id": 2
    }
]
```
**PUT:**
```
HEADER "Authorization":"Token ..."
```
BODY:
```
{
    "delivery_id" : 7,
    "status" : 4  (Customers can only cancel the delivery)
}
```
Response:
```
{
    "message": "Updated Successfully"
}
```
### /api/product/vendor_order/ [GET, PUT]
**GET:**
```
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 5,
        "product_id": 3,
        "timestamp": "2021-01-21T00:21:13.301062Z",
        "delivery_time": "2021-01-21T00:21:13.301062Z",
        "current_status": 1,
        "order_id": 3,
        "customer_id": 6,
        "amount": 2,
        "delivery_address": {
                    "id": 2,
                    "address_name": "deneme",
                    "address": "abc",
                    "postal_code": 123,
                    "country": "abc",
                    "city": "abc",
                    "longitude": 0.0,
                    "latitude": 0.0,
                    "user_id": 3
         }
    },
    {
     ...
    }
]
```
**PUT:**
```
HEADER "Authorization":"Token ..."
```
BODY:
Status and delivery_time keys are optional. No need to give them both
```
{
    "delivery_id" : 3,
    "status" : 3,          (Vendors can change status to all status but cancelling)
    "delivery_time" : {    (This can be set as Estimated delivery time or it can be set when it is delivered)
        "year" : 2020,
        "month" : 8,
        "day" : 18
    }
}
```
Response:
```
{
    "message": "Updated Successfully"
}
```
## Product List Calls
### /api/user/<user_id>/lists/ [GET, POST]
**GET:**

lists of the given user
* returns the **public** lists of the user
* returns both **public** and **private** lists, if the given user is the one logged in
```
GET {{url}}/api/user/6/lists/
```
```
[
...
    {
        "id": 1,
        "name": "custom_list",
        "customer": 6,
        "products": [
            {
                "id": 4,
                "name": "50 Soruda Görelilik Kuramları",
                "brand": "BİLİM VE GELECEK KİTAPLIĞI",
                "labels": [],
                "detail": "",
                "category": {
                    "name": "Books",
                    "parent": "Categories",
                    "id": 8
                },
                "price": 29.02,
                "stock": 2842,
                "sell_counter": 158,
                "rating": 3.8,
                "vendor": 2,
                "picture": null
            }
        ],
        "is_private": false
    },
...
]
```
***
**POST:**

create new list for given user
* must be logged in
```
POST {{url}}/api/user/<id>/lists/
HEADER "Authorization":"Token ..."
BODY:
{
    "name": "mylist",
    "customer": 6,
    "is_private":"false"
}
```
```
{
    "id": 27,
    "name": "mylist",
    "customer": 6,
    "products": [],
    "is_private": true
}
```

### /api/user/<user_id>/list/\<list_id\>/ [GET, PUT]
**GET:**

specified list of the given user
* returns 400 if list is **private** and given user is not logged in
```
GET {{url}}/api/user/6/list/1/
```
```
{
    "id": 1,
    "name": "custom_list",
    "customer": 6,
    "products": [
        {
            "id": 4,
            "name": "50 Soruda Görelilik Kuramları",
            "brand": "BİLİM VE GELECEK KİTAPLIĞI",
            "labels": [],
            "detail": "",
            "category": {
                "name": "Books",
                "parent": "Categories",
                "id": 8
            },
            "price": 29.02,
            "stock": 2842,
            "sell_counter": 158,
            "rating": 3.8,
            "vendor": 2,
            "picture": null
        }
    ],
    "is_private": false
}
```
***
**PUT:**

allows to edit the name and whether is is public/private of given list
```
PUT {{url}}/api/user/6/list/1/
BODY:
{
    "name": "edited name",
    "is_private":"false"
} 
```
```
{
    "id": 1,
    "name": "edited name",
    "customer": 6,
    "products": [...],
    "is_private": false
}
```

***
**DELETE:**

deletes list
* must be logged in as the owner

```
DELETE {{url}}/api/user/6/list/42/
HEADER "Authorization":"Token ..."
```
```
{
    "message": "list, id: 42, is deleted"
}
```

### /api/user/<user_id>/alert_list/ [GET]
alert_list of the given user
* special list which must always be private
* user must be logged in
* to be able to add products to the alerted_list, one needs to use **/api/user/\<user_id\>/list/<list_id>/edit/**. 
```
GET {{url}}/api/user/6/alert_list/
HEADER "Authorization":"Token ..."
```
```
{
    "id": 18,
    "name": "",
    "customer": 6,
    "products": [],
    "is_private": true
}
```

### /api/user/\<user_id\>/list/<list_id>/edit/ [POST,DELETE]
**POST:**

adds product to the given list
* user must be logged in
```
POST {{url}}/api/user/6/list/18/edit/
HEADER "Authorization":"Token ..."
BODY:
{
    "product_id":"3"
}
```
```
{
    "id": 18,
    "name": "",
    "customer": 6,
    "products": [
        {
            "id": 3,
            "name": "Iphone XS 64GB",
            "brand": "Apple",
            "labels": [
                "10% off"
            ],
            "categories": [],
            "price": 11211.52,
            "stock": 48,
            "sell_counter": 0,
            "rating": 0.0,
            "vendor": 2,
            "picture": null
        }
    ]
}
```
***
**DELETE:**

removes product from given list
```
DELETE {{url}}/api/user/6/list/18/edit/
HEADER "Authorization":"Token ..."
BODY:
{
    "product_id":"3"
}
```
```
{
    "id": 18,
    "name": "",
    "customer": 6,
    "products": []
}
```

### /api/product/categories/ [GET]
* returns the list of available categories
* it does not return the default category, named `Categories`
```
GET /api/product/categories/
```
```
[
...
    {
        "name": "Electronics",
        "parent": "Categories",
        "id": 3
    },
    {
        "name": "Home",
        "parent": "Categories",
        "id": 4
    },
...
]
```



## Cart Calls

### /api/user/cart/ [GET, POST, PUT, DELETE]
* all requests return the final cart with a response code `200` (except DELETE, see below)
* requires to be logged in as a customer

**GET**:

returns the cart
```
GET /api/user/cart/
HEADER "Authorization":"Token ..."
```
```
[
    ...,
    {
        "id": 5,
        "amount": 18,
        "product": 19,
        "customer": 6
    },
    ...
]
```

**POST**:

adds product to the cart
* if product already in the cart, increases the amount inside the object
```
POST /api/user/cart/
HEADER "Authorization":"Token ..."
BODY:
{
    "product_id": 3,
    "amount": 18
}
```
```
[
    ...,
    {
        "id": 5,
        "amount": 18,
        "product": 19,
        "customer": 6
    },
    ...
]
```

**PUT**:

edit the amount in the cart
```
PUT /api/user/cart/
HEADER "Authorization":"Token ..."
BODY:
{
    "product_id": 19,
    "amount":1755
}
```
```
[
    ...,
    {
        "id": 5,
        "amount": 1755,
        "product": 19,
        "customer": 6
    },
    ...
]
```

**DELETE**:

remove product from the cart
* if product not in cart, status code will be `204`
```
DELETE /api/user/cart/
HEADER "Authorization":"Token ..."
BODY:
{
    "product_id": 5
}
```
```
[...]
```
Note that object with `product = 5` is deleted

## Location Calls
### /api/location/vendor/\<id\>/ [GET]
* gets locations of the vendor
* this will not work for other user types
```
GET {{url}}/api/location/vendor/<id>/ 
```
```
[
    {
        "id": 1,
        "address_name": "address_name",
        "address": "address_1",
        "country" : "country1",
        "city" : "city1",
        "postal_code": 12345,
        "longitude": 0.0,
        "latitude": 0.0,
        "user": 3
    },
    {
        "id": 2,
        "address_name": "address_name",
        "address": "address_2",
        "country" : "country2",
        "city" : "city2",
        "postal_code": 12345,
        "longitude": 0.0,
        "latitude": 0.0,
        "user": 3
    }
]
```
### /api/location/byuser/ [GET]
```
GET {{url}}/api/location/byuser/ 
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 1,
        "address_name": "address_name",
        "address": "address_1",
        "country" : "country1",
        "city" : "city1",
        "postal_code": 12345,
        "longitude": 0.0,
        "latitude": 0.0,
        "user": 3
    },
    {
        "id": 2,
        "address_name": "address_name",
        "address": "address_2",
        "country" : "country2",
        "city" : "city2",
        "postal_code": 12345,
        "longitude": 0.0,
        "latitude": 0.0,
        "user": 3
    }
]
```
### /api/location/byuser/ [POST]
* longitude and latitude fields can be used for google maps
```
POST {{url}}/api/location/byuser/
HEADER "Authorization":"Token ..."
BODY:
{
    "address_name": "address_new name",
    "address": "address_user2",
    "country" : "country1",
    "city" : "city1",
    "postal_code": 12345,
    "user": 2
}
```
```
{
    "id": 11,
    "address_name": "address_new name",
    "address": "address_user2",
    "country" : "country1",
    "city" : "city1",
    "postal_code": 12345,
    "longitude": 0.0,
    "latitude": 0.0,
    "user": 2
}
```
### /api/location/byuser/\<id\>/ [PUT]
* id = location id
```
PUT {{url}}/api/location/byuser/<id>/
HEADER "Authorization":"Token ..."
BODY:
{
    "address_name": "address_name",
    "address": "address_2",
    "country" : "country1",
    "city" : "city1",
    "postal_code": 12345,
    "user": "2"
}
```
```
{
    "id": 11,
    "address_name": "address_name",
    "address": "address_2",
    "country" : "country1",
    "city" : "city1",
    "postal_code": 12345,
    "longitude": 0.0,
    "latitude": 0.0,
    "user": 2
}
```
### /api/location/byuser/\<id\>/ [DELETE]
* id = location id
* returns 204
```
DELETE {{url}}/api/location/byuser/<id>/
HEADER "Authorization":"Token ..."
```
```
{
    "id": 11,
    "address_name": "address_name",
    "address": "address_2",
    "country" : "country1",
    "city" : "city1",
    "postal_code": 12345,
    "longitude": 0.0,
    "latitude": 0.0,
    "user": 2
}
```

## Comment Calls
### /api/product/comment/\<id\>/ [GET]
* list of all comments of a product
* id = product id
```
GET {{url}}/api/product/comment/<id>/
```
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
### /api/product/comment/\<pid\>/\<uid\>/ [GET]
* user's comment if available
* pid = product id
* uid = user id
```
GET {{url}}/api/product/comment/\<pid\>/\<uid\>/
HEADER "Authorization":"Token ..."
```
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
### /api/product/comment/user/\<id\>/all/ [GET]
* list of all comments of a user
* if a comment is anonymous, it will not be in the response. 
* id in the path is user id.
```
GET {{url}}/api/product/comment/user/<id>/all/
```
```
[
    {
        "id": 1,
        "timestamp": "2021-01-19T11:48:20.537485Z",
        "body": "my comment updated",
        "rating": 2,
        "is_anonymous": false,
        "customer": null,
        "product": 1
    }
]
```
### /api/product/comment/ [POST]
* You should check whether user has a comment on that product.
* If user has a comment on that product, use put request to update it.
* Rating shouldn't be null.
```
POST {{url}}/api/product/comment/
HEADER "Authorization":"Token ..."
BODY:
{
    "body": "my comment 4",
    "rating": 3,
    "customer": 28,
    "is_anonymous": false,
    "product": 9
}
```
```
{
        "id": 4,
        "timestamp": "2020-12-07T06:34:28.693269Z",
        "body": "my comment 4",
        "rating": 3,
        "is_anonymous": false,
        "customer": 28,
        "product": 9
}
```
### /api/product/comment/update/\<id\>/ [PUT]
* id = comment id
```
PUT {{url}}/api/product/comment/update/<id>/
HEADER "Authorization":"Token ..."
BODY:
{   
    "id": 1,
    "body": "my comment updated",
    "rating": 2,
    "customer": 28,
    "is_anonymous": false,
    "product": 9
}
```
```
{
        "id": 1,
        "timestamp": "2020-12-07T06:34:28.693269Z",
        "body": "my comment updated",
        "rating": 2,
        "is_anonymous": false,
        "customer": 28,
        "product": 9
}
```
### /api/product/comment/update/\<id\>/ [DELETE]
* id = comment id
* returns 204
```
DELETE {{url}}/api/product/comment/update/<id>/ 
HEADER "Authorization":"Token ..."
```
## Messaging Calls
### /api/message/conversations/ [GET]
* list of all the conversations of  the user
* "new_messages" means number of unvisited conversations
* each conversation block includes information of the last message of the conversation
```
GET {{url}}/api/message/conversations/
HEADER "Authorization":"Token ..."
```
```
{
    "new_messages": 0,
    "conversations": [
        {
            "id": 3,
            "last_message_body": "Hello user1",
            "last_message_timestamp": "2021-01-18T13:51:51.522905Z",
            "user_id": 3,
            "email": "",
            "first_name": "",
            "last_name": "",
            "date_joined": "2021-01-18T04:17:40Z",
            "last_login": "2021-01-18T04:17:49Z",
            "user_type": 1,
            "bazaar_point": 0,
            "company": "",
            "is_visited": true
        },
        {
            "id": 4,
            "last_message_body": "Hello vendor1",
            "last_message_timestamp": "2021-01-18T13:53:32.812412Z",
            "user_id": 4,
            "email": "",
            "first_name": "",
            "last_name": "",
            "date_joined": "2021-01-18T04:18:12Z",
            "last_login": null,
            "user_type": 2,
            "bazaar_point": 0,
            "company": "",
            "is_visited": true
        }
    ]
}
```
### /api/message/\<id\>/ [GET]
* list of all messages between two users
* "body" means message body
* each message block includes information of the user who send it
* each conversation has 2 users. Therefore the user send this request might be user1 or user2. 
* "is_user1" is True when the sender of that message is user1
* "am_I_user1" is True when the user who send the request is user1 in the conversation.

```
GET {{url}}/api/message/<id>/
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 2,
        "timestamp": "2021-01-18T13:47:31.091976Z",
        "body": "I am user2",
        "is_user1": true,
        "is_visited_by_user1": true,
        "is_visited_by_user2": false,
        "conversation": 3,
        "am_I_user1": true,
        "email": "myuser1",
        "first_name": "",
        "last_name": "",
        "date_joined": "2021-01-18T01:23:14Z",
        "last_login": "2021-01-18T01:23:22Z",
        "user_type": 1,
        "bazaar_point": 0,
        "company": "",
        "user_id": 2
    },
    {
        "id": 3,
        "timestamp": "2021-01-18T13:51:51.522905Z",
        "body": "Hello user1",
        "is_user1": false,
        "is_visited_by_user1": true,
        "is_visited_by_user2": true,
        "conversation": 3,
        "am_I_user1": true,
        "email": "myuser2",
        "first_name": "",
        "last_name": "",
        "date_joined": "2021-01-18T04:17:40Z",
        "last_login": "2021-01-18T04:17:49Z",
        "user_type": 1,
        "bazaar_point": 0,
        "company": "",
        "user_id": 3
    }
]
```
### /api/message/all/ [GET]
* list of all the conversations of  the user with all the message is inluded in conversation
* "new_messages" means number of unvisited conversations
* each conversation block includes information of the last message of the conversation
* each conversation has 2 users. Therefore the user send this request might be user1 or user2. 
* "is_user1" is True when the sender of that message is user1
* "am_I_user1" is True when the user who send the request is user1 in the conversation.
* "is_visited" property will be True if the user sends a request to the previous API. 
```
GET {{url}}/api/message/all/
HEADER "Authorization":"Token ..."
```
```
{
    "new_messages": 1,
    "conversations": [
        {
            "id": 5,
            "last_message_body": "Are you there?",
            "last_message_timestamp": "2021-01-20T08:06:43.295024Z",
            "am_I_user1": false,
            "user_id": 2,
            "email": "myuser1@a.com",
            "first_name": "",
            "last_name": "",
            "date_joined": "2021-01-18T01:23:14Z",
            "last_login": "2021-01-18T01:23:22Z",
            "user_type": 1,
            "bazaar_point": 0,
            "company": "",
            "is_visited": false,
            "messages": [
                {
                    "id": 11,
                    "timestamp": "2021-01-20T08:06:43.295024Z",
                    "body": "Are you there?",
                    "is_user1": true,
                    "is_visited_by_user1": true,
                    "is_visited_by_user2": false,
                    "conversation": 5
                },
                {
                    "id": 9,
                    "timestamp": "2021-01-20T08:05:40.730297Z",
                    "body": "How are you?",
                    "is_user1": true,
                    "is_visited_by_user1": true,
                    "is_visited_by_user2": false,
                    "conversation": 5
                },
                {
                    "id": 8,
                    "timestamp": "2021-01-20T08:04:50.057176Z",
                    "body": "Hello user2",
                    "is_user1": true,
                    "is_visited_by_user1": true,
                    "is_visited_by_user2": false,
                    "conversation": 5
                }
            ]
        }
    ]
}
```
### /api/message/ [POST]
* Send message to a user
* Returns 201
```
POST {{url}}/api/message/
HEADER "Authorization":"Token ..."
BODY:
{
    "receiver_username": "myvendor1",
    "body": "Hello vendor1"
}
```
```
{
        "id": 4,
        "timestamp": "2020-12-07T06:34:28.693269Z",
        "body": "my comment 4",
        "rating": 3,
        "is_anonymous": false,
        "customer": 28,
        "product": 9
}
```
## Notification Calls
### /api/message/notifications/ [GET]
* list of all the notifications of  the user
* "new_notifications" means number of unvisited notifications
```
GET {{url}}/api/message/notifications/
HEADER "Authorization":"Token ..."
```
```
{
    "new_notifications": 0,
    "notifications": [
        {
            "id": 5,
            "body": "Your delivery with id 6 is now Preparing",
            "timestamp": "2021-01-25T16:01:02.786339Z",
            "type": "",
            "is_visited": true,
            "user": 3,
            "delivery_id": 6,
            "delivery": [
                {
                    "id": 6,
                    "product_id": 1,
                    "timestamp": "2021-01-25T15:55:22.171269Z",
                    "delivery_time": "2021-02-01T15:55:22.165278Z",
                    "current_status": 1,
                    "order_id": 6,
                    "customer_id": 3,
                    "amount": 1,
                    "location_id": 1
                }
            ]
        }
    ]
}
```
### /api/message/notifications/ [POST]
* make all notifications of the user visited
* returns 202
```
POST {{url}}/api/message/notifications/
HEADER "Authorization":"Token ..."
```
## Admin Calls
### /api/message/admin/report/ [GET]
* list of all of the reports in the system
* only admin tokens can reach this response
```
GET {{url}}/api/message/admin/report/
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 5,
        "report_type": 1,
        "timestamp": "2021-01-30T17:21:42.337013Z",
        "user": 5,
        "reported_user": 1,
        "comment": null
    },
    {
        "id": 6,
        "report_type": 2,
        "timestamp": "2021-01-30T17:24:03.926777Z",
        "user": 5,
        "reported_user": null,
        "comment": 6
    }
]
```
### /api/message/admin/report/ [POST]
* report_type = 1 means reporting user.
* report_type = 2 means reporting comment
* reported_id is evaluated according to report_type. It is the id of what you reported.
```
POST {{url}}/api/message/admin/report/
HEADER "Authorization":"Token ..."
BODY:
{
    "report_type": 2,
    "reported_id": 6
}
```
```
{
    "message": "You have already reported this issue."
}
```
### /api/message/admin/report/ [DELETE]
* report_type = 1 means reporting user.
* report_type = 2 means reporting comment
* reported_id is evaluated according to report_type. It is the id of what you reported.
```
DELETE {{url}}/api/message/admin/report/
HEADER "Authorization":"Token ..."
BODY:
{
    "report_id": 7
}
```
```
{
    "message": "Report is deleted."
}
```
### /api/message/admin/comment/ [GET]
* list of all of the comments in the system
* only admin tokens can reach this response
```
GET {{url}}/api/message/admin/comment/
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 6,
        "timestamp": "2021-01-30T17:23:52.317154Z",
        "body": "my comment",
        "rating": 5,
        "is_anonymous": false,
        "customer": 3,
        "product": 1
    }
]
```
### /api/message/admin/comment/ [DELETE]
* only admin tokens can use this endpoint
```
DELETE {{url}}/api/message/admin/comment/
HEADER "Authorization":"Token ..."
BODY:
{
    "comment_id": 5
}
```
```
{
    "message": "Comment is deleted."
}
```
### /api/message/admin/ban/ [GET]
* list of all of the users with "is_banned" field.
* only admin tokens can use this endpoint
```
GET {{url}}/api/message/admin/ban/
HEADER "Authorization":"Token ..."
```
```
[
    {
        "id": 1,
        "email": "admin@admin.com",
        "first_name": "",
        "last_name": "",
        "date_joined": "2021-01-18T01:22:04Z",
        "last_login": "2021-01-18T01:22:40Z",
        "user_type": 3,
        "bazaar_point": 0,
        "company": "",
        "is_banned": true
    },
    {
        "id": 3,
        "email": "myuser2@a.com",
        "first_name": "",
        "last_name": "",
        "date_joined": "2021-01-18T04:17:40Z",
        "last_login": "2021-01-18T04:17:49Z",
        "user_type": 1,
        "bazaar_point": 0,
        "company": "",
        "is_banned": false
    }
]
```
### /api/message/admin/ban/ [POST]
* only admin tokens can use this endpoint
* it toggles the "is_banned" field of the user
```
POST {{url}}/api/message/admin/ban/
HEADER "Authorization":"Token ..."
BODY:
{
    "user_id": 1
}
```
```
{
    "message": "User is banned."
}
or
{
    "message": "Ban of the user is removed."
}
```