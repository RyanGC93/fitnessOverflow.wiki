The fitnessOverflow API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

*   [Answers](#answers)
*   [Questions](#questions)

* * *

[](#answers)Answers
---------------




Endpoints for the `Answers` resource:

*   [Vote](#vote) - `POST /api/answer/:id/vote`
*   [Remove Vote](#remove-vote) - `DELETE /api/answer/:id/vote`


* * *

### [](#vote)Vote

Votes on an answer

#### [](#post-apisession)`POST /api/answer/:id/vote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `type` | `string` | Indicates if the vote is up or down | required |
| `userId` | `userId` | Id of the user voting | required |

#### [](#returns)Returns

Returns a [answer](#answer) if successful with the `voted` key set to vote type, and returns an error otherwise.

* * *

### [](#remove-vote)Remove Vote

Removes a user's vote on an answer

#### [](#post-apisession)`DELETE /api/answer/:id/vote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `userId` | `userId` | Id of the user voting | required |

#### [](#returns-1)Returns

Returns a [answer](#answer) if successful with the `voted` key set to null, and returns an error otherwise.

* * *






[](#questions)Questions
---------------




Endpoints for the `Questions` resource:

*   [Vote](#vote) - `POST /api/question/:id/vote`
*   [Remove Vote](#remove-vote) - `DELETE /api/question/:id/vote`


* * *

### [](#vote)Vote

Votes on an question

#### [](#post-apisession)`POST /api/question/:id/vote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `type` | `string` | Indicates if the vote is up or down | required |
| `userId` | `userId` | Id of the user voting | required |

#### [](#returns)Returns

Returns a [question](#question) if successful with the `voted` key set to vote type, and returns an error otherwise.

* * *

### [](#remove-vote)Remove Vote

Removes a user's vote on an question

#### [](#post-apisession)`DELETE /api/question/:id/vote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `userId` | `userId` | Id of the user voting | required |

#### [](#returns-1)Returns

Returns a [question](#question) if successful with the `voted` key set to null, and returns an error otherwise.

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



### Search Questions
* Search Questions - GET /api/search



### Upvote/Downvote Answer


* Vote Question- POST /api/question/:id/vote
* Vote Question Remove - DELETE /api/question/:id/vote