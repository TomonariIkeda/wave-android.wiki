## POST users

Create user.

####  Resource URL
https://localhost/0.1/users

### Parameters
* user_name (required)  
user name

### Example Request
curl -i -X POST -H 'ontent-Type: application/json' -d '{"user_name": "tomo"}' http://localhost:3000/0.1/users

    Status: 201 Created
    {
      "user_id": "7a67e790-acc9-11e2-84c8-211d138a9724"
    }

## GET users

Retrieve user by user_id.

####  Resource URL
https://localhost/0.1/user/:user_id

### Parameters
NONE

### Example Request
curl -i -X GET "http://localhost:3000/0.1/users/f2685680-ab25-11e2-9386-bb93a2fa9342"

    {
        "user_id": "f2685680-ab25-11e2-9386-bb93a2fa9342",
        "user_name": "tomo"
    }


## GET posts

Returns a collection of relevant Posts matching a specified query.

####  Resource URL
https://localhost/0.1/posts

### Parameters
* media_id (required)  
ID of media which post is posted to.

* from (required)  
Time in second. Posts with posted_at property greater than and equal to this value will be returned.

* to (required)  
Time in second. Posts with posted_at property less than and equal to this value will be returned.

### Example Request
curl -i -X GET "http://localhost:3000/0.1/posts?meida_id=f2685680-ab25-11e2-9386-bb93a2fa9342&from=8&to=12"

    {
      "Posts":[
        {
          "text": "hello world!",
          "user_name": "tomo",
          "posted_at": 8
        },
        {
          "text": "I love Wave.",
          "user_name": "smith",
          "posted_at": 8
        }
      ]
    }

## POST posts

Create new post data.

####  Resource URL
https://localhost/0.1/posts

### Parameters
* media_id (required)
ID of media which post is posted to.