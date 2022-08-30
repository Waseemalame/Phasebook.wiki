## Sign up User
* Request
  * Method: Post
  * URL: `/api/users`
  * Headers:
    * Content-Type: application/json
  * Body:

      ``` 
      {
         "id": 1,
         "firstname": "Demo",
         "lastname": "Demo",
         "email": "demo@aa.io"
        }
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
  * body:

    ```
     {
       "id": 1,
       "firstName": "Demo",
       "lastName": "Demo",
       "email": "demo@aa.io",
       "token": ""
      }
## Get Current User
Returns data about the user currently logged in

* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/users/current-user`
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {
         "id": 1,
         "firstname": "Demo",
         "lastname": "Demo",
         "email": "demo@aa.io"
        }
## Get Posts
* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/users/current-user`
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {
         "id": 1,
         "userId": "1",
         "content": "My first post",
        }
## Get Posts
* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/posts`
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {
         "id": 1,
         "userId": "1",
         "content": "My first post",
        }
## Create Post
* Requires Authentication
* Request
  * Method: Post
  * URL: `/api/posts`
  * Body:
   ```
      {
       }
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {

        }
## Get Comments
* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/comments`
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {
         "id": 1,
         "userId": "1",
         "content": "My first post",
        }
## Create Comment
* Requires Authentication
* Request
  * Method: Post
  * URL: `/api/comments`
  * Body:
   ```
      {
       }
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
    * Body:

      ``` 
      {

        }