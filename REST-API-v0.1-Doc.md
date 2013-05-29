## GET post_counts

Retrieve post count at specified column index.

####  Resource URL
https://localhost/0.1/post_counts/:media_id

### Parameters
* indicator_index (optional)  
Column number of indicator. Must be in range of 0 to 12.
Returns every counts of columns when omitted.

### Example Request
curl -i -X GET "http://localhost:3000/0.1/post_counts/f2685680-ab25-11e2-9386-bb93a2fa9342?indicator_index=10"

    Status: 200 OK
    {
      "counts": [
        {
          "indicator_index": "10",
          "count": "17"
        }
      ]
    }

curl -i -X GET "http://localhost:3000/0.1/post_counts/f2685680-ab25-11e2-9386-bb93a2fa9342"

    Status: 200 OK
    {
      "counts": [
        {
          "indicator_index": "5",
          "count": "2"
        },
        {
          "indicator_index": "6",
          "count": "2"
        },
        {
          "indicator_index": "7",
          "count": "4"
        },
        {
          "indicator_index": "8",
          "count": "1"
        }
      ]
    }

## PUT post_counts

Increment count of posts at given column index by one atomically.
If no record with post_count_id is found, the new record will be created.

####  Resource URL
https://localhost/0.1/post_counts

### Parameters
* media_id (required)  
media id

* indicator_index (required)  
Column number of indicator. Must be in range of 0 to 12.

### Example Request
curl -i -X PUT -H 'content-Type: application/json' -d '{"media_id": "f2685680-ab25-11e2-9386-bb93a2fa9342", "indicator_index": "8"}' http://localhost:3000/0.1/post_counts

    Status: 200 OK
    {
      "post_count_id": "7a67e790-acc9-11e2-84c8-211d138a9724",
      "indicator_index": "3",
      "count": "2135"
    }



## POST users

Create user.

####  Resource URL
https://api.wave-i.com/0.1/users

### Parameters
* username (required)  
user name

* email (required)  
email

* password (required)
password

* thumbnail (optional)
Base64 encoded user thumbnail image(160x160).

### Example Request
    curl -i -X POST \
      -H "X-Wave-REST-API-Key: ${REST_API_KEY}"
      -H "content-Type: application/json" \ 
      -d '{"username": "tomo", "email": "tomo@wave-i.com", "password":"c38dah67x", "thumbnail":"/9j/4QAYR..lH1xljyOP//Z"}' \
      https://api.wave-i.com/0.1/users

### Example Response

    Status: 201 Created
    {
      "userId": "7a67e790-acc9-11e2-84c8-211d138a9724",
      "sessionToken": "7a67e790-acc9-11e2-84c8-211d138a9724"
    }


## GET login

Let user login after sign up.

####  Resource URL
https://api.wave-i.com/0.1/login

### Parameters
* username (required)  
user name

* password (required)  
password of user

### Example Request
    curl -X GET \
      -H "X-Wave-REST-API-Key: ${REST_API_KEY}"
      -G \ 
      --data-urlencode 'username=tomo' \
      --data-urlencode 'password=c38dah67x' \
      https://api.wave-i.com/0.1/login

### Example Response

    Status: 200 OK
    {
      "userId": "7a67e790-acc9-11e2-84c8-211d138a9724",
      "sessionToken": "mxi3857xkds093klcixlme21"
    }


## GET users

Retrieve user.

####  Resource URL
https://localhost/0.1/users

### Parameters
* where (optional)
JSON-encoded query constraints.  
Currently supports following constraints:  
{"username": "tomo"}  
{"email": "tomo@example.com"}

### Example Request
    curl -X GET \
      -H "X-Wave-REST-API-Key: ${REST_API_KEY}"
      -G \
      --data-urlencode 'where={"username": "tomo"}' \
      https://api.wave-i.com/0.1/users

### Example Response

    Status: 200 OK
    {
    }
    
    Status: 200 OK
    {
      "username": "tomo"
    }


## PUT users

Update user.

####  Resource URL
https://api.wave-i.com/0.1/users/:user_id

### Parameters
* small_user_thumb (optional) 
Small profile image of user (50px x 50px).

* medium_user_thumb (optional) 
Medium profile image of user (70px x 70px).

* large_user_thumb (optional)  
Large profile image of user (100px x 100px). Image data must be Base64 encoded. For more information, see [Transferring Binary Data Type Values in JSON](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DataFormat.html).

### Example Request
curl -i -X PUT   http://localhost:3000/0.1/users/56656680-ad49-11e2-9431-1deab5f008b7
    curl -X PUT \
      -H "X-Wave-REST-API-Key: ${REST_API_KEY}" \
      -H "X-Wave-Session-Token: mxi3857xkds093klcixlme21"
      -H "content-Type: application/json" \
      -d '{"user_thumb": "/9j/4QAYR..lH1xljyOP//Z"}' \
      https://api.wave-i.com/0.1/users/f2685680-ab25-11e2-9386-bb93a2fa9342

### Example Response

    Status: 200 OK
    {
      "userId": "56656680-ad49-11e2-9431-1deab5f008b7"
    }


## GET posts

Returns a collection of relevant Posts matching a specified query. The results are returned in ascending order.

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
curl -i -X GET "http://localhost:3000/0.1/posts?media_id=f2685680-ab25-11e2-9386-bb93a2fa9342&from=8&to=12"

    {
      "Posts":[
        {
          "user_name": "tomo",
          "user_thumb": "Cf0E+DTX ... rn1xf5Luf/9k=",
          "text": "hello world!",
          "posted_at": 8
        },
        {
          "user_name": "smith",
          "user_thumb": "Cf0E+DTX ... rn1xf5Luf/9k=",
          "text": "I love Wave.",
          "posted_at": 8
        }
      ],
      "from":8,
      "to":8
    }

## POST posts

Create new post data.

####  Resource URL
https://localhost/0.1/posts

### Parameters
* media_id (required)  
ID of media which post is posted to.

* user_id (required)  
ID of user which post belongs to.

* text (required)  
Text of this post.

* posted_at (required)  
Time in second that indicates at which position of media this post is posted.

* y (required)  
Y coordinate of this post.

* indicator_index (optional)
inclement post count at specified index of indicator.

### Example Request
curl -i -X POST -H 'content-Type: application/json' -d '{"media_id": "f2685680-ab25-11e2-9386-bb93a2fa9342", "user_id": "7a67e790-acc9-11e2-84c8-211d138a9724", "text": "Hello Wave!!", "posted_at": "10", "y": "135"}' http://localhost:3000/0.1/posts

    Status: 201 Created
    {
      "post_id": "7a67e790-acc9-11e2-84c8-211d138a9724"
    }