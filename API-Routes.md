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
  * Body:

    ```
     {
       "id": 1,
       "firstName": "Demo",
       "lastName": "Demo",
       "email": "demo@aa.io",
       "token": ""
      }
## Log In User
Logs in a User

* Requires Authentication
* Request
  * Method: Post
  * URL: `/api/session`
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
      {
         "email": "demo@aa.io",
         "password": "password"
       }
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
         "email": "demo@aa.io",
         "token": ""
        }
## Get Current User
Returns data about the user currently logged in

* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/users/current-user`
  * Headers:
    * Content-Type: application/json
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
Gets all posts
* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/posts`
  * Headers:
    * Content-Type: application/json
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
Creates a post
* Requires Authentication
* Request
  * Method: Post
  * URL: `/api/posts`
  * Headers:
    * Content-Type: application/json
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
## Edit Post
Edits a post
* Requires Authentication
* Request
  * Method: Put
  * URL: `/api/posts/:id`
  * Headers:
    * Content-Type: application/json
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
## Delete Post
Deletes a post
* Requires Authentication
* Request
  * Method: Delete
  * URL: `/api/posts/:id`
  * Headers:
    * Content-Type: application/json
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
   ```
    {
     "message": "Successfully deleted",
     "statusCode": 200
     }
## Get Comments
Gets all comments
* Requires Authentication
* Request
  * Method: Get
  * URL: `/api/comments`
  * Headers:
    * Content-Type: application/json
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
Creates a comment
* Requires Authentication
* Request
  * Method: Post
  * URL: `/api/comments`
  * Headers:
    * Content-Type: application/json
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
## Edit Comment
Updates a comment
* Requires Authentication
* Request
  * Method: Put
  * URL: `/api/comments/:id`
  * Headers:
    * Content-Type: application/json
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
## Delete Comment
Deletes a comment
* Requires Authentication
* Request
  * Method: Delete
  * URL: `/api/comments/:id`
  * Headers:
    * Content-Type: application/json
  * Body: none
* Successful Response
  * Status code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
   ```
    {
     "message": "Successfully deleted",
     "statusCode": 200
     }