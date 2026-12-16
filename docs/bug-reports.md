# Bug reports

Two problems I ran into while working through https://dummyjson.com on 16 December 2026. DummyJSON is a mock API built for front end practice, so both may be intended by whoever runs it. I am writing them the way I would write them against a real service: what I sent, what came back, and what I expected instead.

## API-01 A malformed token answers 500 instead of 401

Severity low, priority low. Reproduced on every attempt.

`GET /auth/me` with `Authorization: Bearer abc.def.ghi` returns 500 with `{"message":"invalid token"}`. A wrong but well formed token (`Bearer not-a-real-token`) returns 401 `{"message":"Invalid/Expired Token!"}`. So the two bad token cases are handled differently, and only one of them is a client error.

I expected both to be 4xx. A malformed header is something the client sent wrong, and a 500 says the server broke. Clients that retry on 5xx will keep sending the same bad token, and the message differs between the two cases, which makes error handling on the client harder than it needs to be.

Covered by `04 Error handling / Malformed token`. That test checks the message and accepts 401 or 500, so the run stays green until the status code is fixed.

## API-02 Write requests work without a token

Severity medium, priority medium. Reproduced on every attempt.

`PUT /products/2` and `DELETE /products/2` return 200 with no `Authorization` header and no cookie. Only `GET /auth/me` checks the token. Login hands out an `accessToken` that the write endpoints never ask for.

I expected write endpoints to reject an unauthenticated request with 401, the way `/auth/me` does. On a real service this would mean anyone who can reach the API can change or delete products.

This one is not automated, because a request that asserts a 401 would fail against the API as it is today. I checked it by hand with curl, and again inside the collection run. If it gets fixed, add `PUT /products/2` with no header to `04 Error handling` and expect 401.
