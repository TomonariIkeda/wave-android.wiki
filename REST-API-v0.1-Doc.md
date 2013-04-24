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