_This page is stil being built_

### /api/ [GET]
list of all other requests, useful for exploration
```
GET {{url}}/api/
```
```
{
    "user": "{{url}}/api/user/",
    "vendor": "{{url}}/api/vendor/",
    "customer": "{{url}}/api/customer/",
    "product": "{{url}}/api/product/",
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

### /api/user/login/ [POST]
login request that returns the user and the token
* requires "username", "password" to authenticate
* returns 400 if failed
* returns 200 and "token", "user_id" as JSON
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
    "email": "username",
    "password": "password"
}
```

### /api/user/signup/ [POST]
signup request which sends an email to activate the user later
* requires "username", "password", "user_type"
* returns 400 if requirements not satisfied
* returns 201 if succesful, sends mail to the given email(username)
```
POST {{url}}/api/user/signup/
BODY:
{
    "username": "username",
    "password": "password",
    "user_type": "2"
}
```
```
{
    "message": "An mail has been sent to your email, please check it"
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
    {
        "id": 1,
        "name": "public list - new list",
        "customer": 6,
        "products": [
            {
                "id": 4,
                "name": "50 Soruda Görelilik Kuramları",
                "brand": "BİLİM VE GELECEK KİTAPLIĞI",
                "labels": [],
                "categories": [],
                "price": 29.02,
                "stock": 2842,
                "sell_counter": 158,
                "rating": 3.8,
                "vendor": 2,
                "picture": null
            }
        ]
    }
]
```
***
**POST:**

create new list for given user
* must be logged in
```
POST {{url}}/api/user/<id>/lists/
BODY:
{
    "name": "new list",
    "customer": <id>
}
```
```
{
    "id": 15,
    "name": "new list",
    "customer": <id>,
    "products": []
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
    "name": "mylist",
    "customer": 6,
    "products": [
        {
            "id": 4,
            "name": "50 Soruda Görelilik Kuramları",
            "brand": "BİLİM VE GELECEK KİTAPLIĞI",
            "labels": [],
            "categories": [],
            "price": 29.02,
            "stock": 2842,
            "sell_counter": 158,
            "rating": 3.8,
            "vendor": 2,
            "picture": null
        }
    ]
}
```
***
**PUT:**

allows to edit the name of given list
```
PUT {{url}}/api/user/6/list/1/
BODY:
{
    "name": "edited name"
} 
```
```
{
    "id": 1,
    "name": "edited name",
    "customer": 6,
    "products": [
        {
            "id": 4,
            "name": "50 Soruda Görelilik Kuramları",
            "brand": "BİLİM VE GELECEK KİTAPLIĞI",
            "labels": [],
            "categories": [],
            "price": 29.02,
            "stock": 2842,
            "sell_counter": 158,
            "rating": 3.8,
            "vendor": 2,
            "picture": null
        }
    ]
}
```

***
**DELETE:**

deletes list
* must be logged in as the owner

```
DELETE {{url}}/api/user/6/list/42/
```
```
{
    "message": "list, id: 42, is deleted"
}
```

### /api/user/<user_id>/alert_list/ [GET]
alert_list of the given user
* user must be logged in
* to be able to add products to the alerted_list, one needs to use **/api/user/\<user_id\>/list/<list_id>/edit/**. 
```
GET {{url}}/api/user/6/alert_list/
```
```
{
    "id": 18,
    "name": "",
    "customer": 6,
    "products": []
}
```

### /api/user/\<user_id\>/list/<list_id>/edit/ [POST,DELETE]
**POST:**

adds product to the given list
* user must be logged in
```
POST {{url}}/api/user/6/list/18/edit/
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

## Location Calls
## Comment Calls