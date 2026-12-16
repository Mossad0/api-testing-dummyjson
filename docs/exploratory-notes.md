# Exploratory notes

Notes from working through the endpoints by hand on 16 December 2026, before writing the collection. Written down so the assertions in the collection make sense and so the open questions are not lost.

## Authentication

- `POST /auth/login` sets two cookies, `accessToken` and `refreshToken`, both HttpOnly. `GET /auth/me` answers 200 from the cookie alone, with no `Authorization` header. A browser client never needs the header. Both paths are in the collection, one request each.
- Wrong password: 400 `{"message":"Invalid credentials"}`. Empty body: 400 `Username and password required`.
- Wrong but well formed token: 401 `Invalid/Expired Token!`. Malformed token (`abc.def.ghi`): 500 `{"message":"invalid token"}`. A 500 for bad input looks wrong to me; I would raise it and expect 401. The test checks the message and accepts 401 or 500 so that a fix does not turn the run red.
- `refreshToken` comes back from login but there is no endpoint to use it. Token expiry is untested.

## Products

- `limit=0` returns all 194 products and the response echoes `limit: 194`. A limit of zero returning everything is surprising. `limit=-1` and `limit=abc` both answer 400 with `Invalid 'limit' - should be a positive number`.
- `skip` past the end returns an empty array and `limit: 0`.
- Search: `q=phone` returns 23 products, and the titles do not all contain "phone" (Apple AirPods Max, Apple iPhone Charger). It looks like description and category are searched too. The test only asserts that results come back and the limit is respected.
- Unknown id: 404 `Product with id '999999' not found`. Same message for PUT, PATCH and DELETE on a missing id.
- An unknown route (`/nope`) answers with an HTML page, not JSON. Anything that parses every response as JSON will break there.

## Writes

- `POST /products/add` answers 201 with the object it would have stored and `id: 195`, the same id on every call. `GET /products/195` is 404. Nothing is stored, so the collection has no read-back step after create.
- `PUT /products/{id}` merges. Fields left out of the body keep their old values, so it behaves like PATCH. A real PUT would replace the object and drop the rest. Fine for a mock API, but it changes what the assertion can say.
- `PATCH` changes only the fields it receives.
- `DELETE` answers 200 with `isDeleted: true` and `deletedOn`, and `GET` on the same id still returns 200.
- Writes work with no token at all. `PUT` and `DELETE` returned 200 without an `Authorization` header; only `/auth/me` checks it.

## Open questions

- Does `limit=0` mean "all products" on purpose, or should it return an empty page?
- Should a malformed token really produce 500?
- Should the write endpoints require a token? Right now anyone can change a product.
- `POST /products/add` returns the same id every time. If a client stores that id, the next create will look like the same product.
