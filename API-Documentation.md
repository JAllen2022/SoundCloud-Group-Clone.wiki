Documentation Here

## Users 

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "Johnnyjohn",
      "display_name": "Shmitty",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "Johnnyjohn",
      "display_name": "Shmitty",
      "email": "john.smith@gmail.com",
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "Johnnyjohn",
        "display_name": "Schmitty",
        "email": "john.smith@gmail.com",
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "Johnnyjohn",
        "display_name": "Schmitty",
        "email": "john.smith@gmail.com",
      }
    }
    ```

## Tracks

### Get all Tracks

Returns all the tracks.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/tracks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Tracks":[
        {
          "id": 1,
          "user_id": 1,
          "title": "Nobody's Perfect",
          "artist": "J. Cole",
          "description": {
             "released_by": "Roc Nation LLC",
             "released_date": "27 September 2011"
          },
          "length": 3.10,
          "liked": true,
          "num_likes": 8000,
          "num_comments": 2000,
          "cover_image": "image url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get all Tracks uploaded or liked by the Current User

Returns all the tracks.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/tracks/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Tracks":[
        {
          "id": 1,
          "user_id": 1,
          "title": "Nobody's Perfect",
          "artist": "J. Cole",
          "description": {
             "released_by": "Roc Nation LLC",
             "released_date": "27 September 2011"
          },
          "length": 3.10,
          "liked": true,
          "num_likes": 8000,
          "num_comments": 2000,
          "cover_image": "image url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a Track from an id

Returns the details of a track specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/tracks/:trackId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "Nobody's Perfect",
      "artist": "J. Cole",
      "description": {
         "released_by": "Roc Nation LLC",
         "released_date": "27 September 2011"
      },
      "length": 3.10,
      "liked": true,
      "num_likes": 8000,
      "num_comments": 2000,
      "cover_image": "image url",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "User": {
        "id": 1,
        "display_name": "Schmitty",
      },
      "Comments": [
        {
          "id": 1,
          "song_id": 1,
          "user_id": 1,
          "body": "Great song!!!",
          "time": 0.50,
        }
      ]
    }
    ```

* Error response: Couldn't find a Track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Track

Creates and returns a new track.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/tracks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Nobody's Perfect",
      "artist": "J. Cole",
      "description": "Released by: Roc Nation LLC Release date: 27 September 2011",
      "cover_image": "img url",
      "length": 3.10,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "Nobody's Perfect",
      "artist": "J. Cole",
      "description": "Released by: Roc Nation LLC Release date: 27 September 2011",
      "length": 3.10,
      "cover_image": "img url",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title must be 50 characters or less",
        "artist": "Artist name must be 50 characters or less",
        "description": "Description must be 25 characters or more",
        "length": "Must be less than 5.00",
        "cover_image": "Image URL must be valid"
      }
    }
    ```

### Edit a Track

Updates and returns an existing track.

* Require Authentication: true
* Require proper authorization: Track must belong to the current user
* Request
  * Method: PUT
  * URL: /api/tracks/:trackId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Nobody's Perfect",
      "artist": "J. Cole",
      "description": "TBD",
      "length": 3.10,
      "cover_image": "Different image url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Nobody's Perfect",
      "artist": "J. Cole",
      "description": "TBD",
      "length": 3.10,
      "cover_image": "Different image url",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title must be 50 characters or less",
        "artist": "Artist name must be 50 characters or less",
        "description": "Description must be 25 characters or more",
        "length": "Must be less than 5.00",
        "cover_image": "Image URL must be valid"
      }
    }
    ```

* Error response: Couldn't find a Track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Track

Deletes an existing track.

* Require Authentication: true
* Require proper authorization: Track must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/tracks/:trackId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```
