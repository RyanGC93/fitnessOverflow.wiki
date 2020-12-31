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

### [](#search)Search

Searches for questions that include a specific key word

#### [](#post-apisession)`DELETE /api/question/search

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `keyword` | `string` | Keyword to search for | required |

#### [](#returns-1)Returns

Returns an object containing all [questions](#question) that match the search if successful, and returns an error otherwise.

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

### [](#question-object)Question Object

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
  "rating": 24,
  "voted": false
}






### Search Questions
* Search Questions - GET /api/search
