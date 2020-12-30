API Documentation
=================

[Jump to bottom](#wiki-pages-box)

Soon-Mi Sugihara edited this page on Oct 18 · [5 revisions](/appacademy-starters/express-project-planning-example/wiki/API-Documentation/_history)

The Bluebird API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

*   [Users](#users)
*   [Chirps](#chirps)
*   [Likes](#likes)

* * *

[](#users)Users
---------------

Endpoints for the `Users` resource:

*   [Log In](#log-in) - `POST /api/session`
*   [Sign Up](#sign-up) - `POST /api/users`
*   [Log Out](#log-out) - `DELETE /api/session`
*   [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

* * *

### [](#log-in)Log In

Logs in an existing user

#### [](#post-apisession)`POST /api/session`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password` | `string` | `password` of the user logging in | required |

#### [](#returns)Returns

Returns a [current user object](#current-user-object) if successful and sets an HTTP-only auth cookie, and returns an error otherwise.

* * *

### [](#sign-up)Sign Up

Creates a new user

#### [](#post-apiusers)`POST /api/users`

#### [](#body-parameters-1)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `username` | `string` | Desired `username` of the new user | required |
| `email` | `string` | Desired `email` of the new user | required |
| `password` | `string` | Desired `password` of the new user | required |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### [](#returns-1)Returns

Returns a [current user object](#current-user-object) if successful and sets an HTTP-only auth cookie, and returns an error otherwise.

* * *

### [](#log-out)Log Out

Logs out the current user, **requires authentication with a cookie**

#### [](#delete-apisession)`DELETE /api/session`

#### [](#returns-2)Returns

Returns a [success message](#success-message) and remove the HTTP-only auth cookie if successful, and returns an error otherwise.

* * *

### [](#retrieve-single-user)Retrieve Single User

#### [](#get-apiusersid)`GET /api/users/:id`

#### [](#path-parameters)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the user | required |

#### [](#returns-3)Returns

Returns a [user object](#user-object) if successful, and returns an error otherwise.

* * *

[](#chirps)Chirps
-----------------

Endpoints for the `Chirps` resource:

*   [Retrieve All Chirps](#retrieve-all-chirps) - `GET /api/chirps`
*   [Retrieve a Single Chirp](#retrieve-a-single-chirp) - `GET /api/chirps/:id`
*   [Create a Chirp](#create-a-chirp) - `POST /api/chirps`
*   [Edit a Chirp](#edit-a-chirp) - `PUT /api/chirps/:id`
*   [Delete a Chirp](#delete-a-chirp) - `DELETE /api/chirps/:id`

* * *

### [](#retrieve-all-chirps)Retrieve All Chirps

Retrieves all the chirps

#### [](#get-apichirps)`GET /api/chirps`

#### [](#query-parameters)Query Parameters

Filters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `limit` | `number` | `limit` of how many chirps can be retrieved at one time | optional, default of 20, max of 100 |
| `cursor` | `number` | a `cursor` for use in pagination, starting point of the list returned | optional |

#### [](#returns-4)Returns

Returns an array of [chirp object](#chirp-object)s if successful, and returns an error otherwise

* * *

### [](#retrieve-a-single-chirp)Retrieve a Single Chirp

Retrieves a single chirp with the specified id

#### [](#get-apichirpsid)`GET /api/chirps/:id`

#### [](#path-parameters-1)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the chirp to retrieve | required |

#### [](#returns-5)Returns

Returns a [chirp object](#chirp-object) if successful, and returns an error otherwise.

* * *

### [](#create-a-chirp)Create a Chirp

Creates a new chirp for the current user, **requires authentication with a cookie**

#### [](#post-apichirps)`POST /api/chirps`

#### [](#body-parameters-2)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `body` | non-empty `string` | message `body` of the chirp being created | required |

#### [](#returns-6)Returns

Returns the created [chirp object](#chirp-object) if successful, and returns an error otherwise.

* * *

### [](#edit-a-chirp)Edit a Chirp

Edits an existing chirp of the current user, **requires authentication with a cookie**

#### [](#put-apichirpsid)`PUT /api/chirps/:id`

#### [](#path-parameters-2)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the chirp to edit | required |

#### [](#body-parameters-3)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `body` | non-empty `string` | message `body` of the chirp being edited | required |

#### [](#returns-7)Returns

Returns the edited [chirp object](#chirp-object) if successful, and returns an error otherwise.

* * *

### [](#delete-a-chirp)Delete a Chirp

Deletes an existing chirp of the current user, **requires authentication with a cookie**

#### [](#delete-apichirpsid)`DELETE /api/chirps/:id`

#### [](#path-parameters-3)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the chirp to edit | required |

#### [](#returns-8)Returns

Returns a [success message](#success-message) if successful, and returns an error otherwise.

* * *

[](#likes)Likes
---------------

Endpoints for the `Likes` resource:

*   [Like a Chirp](#like-a-chirp) - `POST /api/chirps/:id/likes`
*   [Unlike a Chirp](#unlike-a-chirp) - `DELETE /api/chirps/:id/likes`

* * *

### [](#like-a-chirp)Like a Chirp

Creates a like between the current user and the specified chirp that the user has not liked yet and did not create, **requires authentication with a cookie**

#### [](#post-apichirpsidlikes)`POST /api/chirps/:id/likes`

#### [](#path-parameters-4)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the chirp to like | required |

#### [](#returns-9)Returns

Returns the chirp liked as a [chirp object](#chirp-object) with the `liked` key set to `true` if successful, and returns an error otherwise.

* * *

### [](#unlike-a-chirp)Unlike a Chirp

Deletes a like between the current user and the specified chirp that the user has liked and did not create, **requires authentication with a cookie**

#### [](#delete-apichirpsidlikes)`DELETE /api/chirps/:id/likes`

#### [](#path-parameters-5)Path Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `ID` | `id` of the chirp to unlike | required |

#### [](#returns-10)Returns

Returns the chirp unliked as a [chirp object](#chirp-object) with the `liked` key set to `false` if successful, and returns an error otherwise.

* * *

[](#objects)Objects
-------------------

### [](#current-user-object)Current User Object

{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}

### [](#user-object)User Object

{
  "id": 1,
  "username": "zagreus"
}

### [](#success-message)Success Message

{
  "message": "success"
}

### [](#chirp-object)Chirp Object

{
  "id": 41,
  "body": "Hello World!",
  "authorId": 1,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
  "Author": {
    "id": 1,
    "username": "zagreus"
  },
  "numLikes": 24,
  "liked": false
}

### Pages 6

*   **[Home](/appacademy-starters/express-project-planning-example/wiki)**
*   **[API Documentation](/appacademy-starters/express-project-planning-example/wiki/API-Documentation)**
*   **[Database Schema](/appacademy-starters/express-project-planning-example/wiki/Database-Schema)**
*   **[Frontend Routes](/appacademy-starters/express-project-planning-example/wiki/Frontend-Routes)**
*   **[MVP Feature List](/appacademy-starters/express-project-planning-example/wiki/MVP-Feature-List)**
*   **[User Stories](/appacademy-starters/express-project-planning-example/wiki/User-Stories)**

##### Clone this wiki locally

*   © 2020 GitHub, Inc.

The fitnessOverflow API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.


### Search Questions
* Search Questions - GET /api/search


### Upvote/Downvote Answer

* Vote Answer - POST /api/answer/:d/vote
* Vote Answer Remove - DELETE /api/answer/:d/vote

* Vote Question- POST /api/question/:d/vote
* Vote Question Remove - DELETE /api/question/:d/vote