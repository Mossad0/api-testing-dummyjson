# Bug reports

Two problems I hit while working through https://dummyjson.com. I found them on 16 December, and on 17 December I re-ran the commands below by hand with curl, so the status codes and bodies here are from that run. DummyJSON is a mock API built for front end practice, so both may be intended by whoever runs it. I am writing them the way I would write them against a real service: what I sent, what came back, and what I expected instead.

## API-01 A malformed token answers 500 instead of 401

Severity low, priority low. Reproduced on every attempt.

Two different bad tokens, both sent by hand with curl and no cookie jar:

```
$ curl -i https://dummyjson.com/auth/me -H 'Authorization: Bearer abc.def.ghi'
HTTP/2 500
{"message":"invalid token"}

$ curl -i https://dummyjson.com/auth/me -H 'Authorization: Bearer not-a-real-token'
HTTP/2 401
{"message":"Invalid/Expired Token!"}
```

The token that is not a JWT at all produces a server error, the token that is a JWT with the wrong signature produces a client error, and the message differs between the two.

I expected both to be 4xx. A malformed header is something the client sent wrong, and a 500 says the server broke. Clients that retry on 5xx will keep sending the same bad token, and two different messages for the same problem makes error handling on the client harder than it needs to be.

`04 Error handling / Malformed token` was added to the collection afterwards to keep this visible. That request clears the login cookie before it runs, so the 401 or 500 it gets comes from the token and not from a session cookie, and the assertion accepts either code so the run stays green until the status is fixed.

## API-02 Write requests work without a token

Severity medium, priority medium. Reproduced on every attempt.

curl sends no cookies unless you give it a cookie jar, so these two requests carried nothing but the body:

```
$ curl -i -X PUT https://dummyjson.com/products/2 \
    -H 'Content-Type: application/json' -d '{"title":"unauth write check"}'
HTTP/2 200
{"id":2,"title":"unauth write check","price":19.99,...}

$ curl -i -X DELETE https://dummyjson.com/products/2
HTTP/2 200
{"id":2,"title":"Eyeshadow Palette with Mirror",...,"isDeleted":true,...}
```

Both changed the product. Only `GET /auth/me` checks the token; login hands out an `accessToken` that the write endpoints never ask for.

I expected write endpoints to reject an unauthenticated request with 401, the way `/auth/me` does. On a real service this would mean anyone who can reach the API can change or delete products.

This one is not automated, because a request that asserts a 401 would fail against the API as it is today. If it gets fixed, add `PUT /products/2` with no header to `04 Error handling` and expect 401.
