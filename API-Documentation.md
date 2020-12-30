The fitnessOverflow API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.


### Search Questions
* Search Questions - GET /api/search


### Upvote/Downvote Answer

* Vote Answer - POST /api/answer/:d/vote
* Vote Answer Remove - DELETE /api/answer/:d/vote

* Vote Question- POST /api/question/:d/vote
* Vote Question Remove - DELETE /api/question/:d/vote