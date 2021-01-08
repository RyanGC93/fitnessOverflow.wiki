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

### [](#vote)Upvote

Upvotes an answer. If the user already has a vote on this answer, delete that vote and then upvote the answer.

#### [](#post-apisession)`PATCH /questions/:questionId/answer/:answerId/upvote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |

#### [](#returns)Returns

Returns a [votesInfo](#answer) if successful with the total rating of the question, and returns an error otherwise.

* * *

### [](#remove-vote) Downvote

Downvotes an answer. If the user already has a vote on this answer, delete that vote and then downvote the answer.

#### [](#post-apisession)`PATCH /questions/:questionId/answer/:answerId/downvote`

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |


#### [](#returns-1)Returns

Returns a [votesInfo](#answer) if successful with the total rating of the question, and returns an error otherwise.


* * *



* * *

### [](#search)Search

Searches for questions that include a specific key word

#### [](#post-apisession)`GET /api/search/?search=query

#### [](#body-parameters)Body Parameters

| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |


#### [](#returns-1)Returns

Returns an object containing all [questions](#question) that have titles that include the query.

* * *


Votes Info Object
{
  "totalVotes": 2}

Search Questions Object
{
  questions: [questionObject1, questionObject2]
}






