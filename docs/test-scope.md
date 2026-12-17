# Test scope

API under test: `https://dummyjson.com`. Public, no key. Demo login: `emilys` / `emilyspass`.

## Covered

| Folder | Requests | What it checks |
| --- | --- | --- |
| 01 Auth | 5 | Login with valid and wrong credentials, empty body; `/auth/me` without a token, with the cookie from login, with the bearer token, with a wrong token |
| 02 Products - read | 4 | First page of the list, single product by id, second page with `skip`, search with a `limit` |
| 03 Products - write | 4 | Create, PUT, PATCH, DELETE on a seed product |
| 04 Error handling | 6 | Unknown product, invalid `limit`, login without credentials, wrong token, malformed token, created id that is not in the catalogue |
| 05 Data driven | 2 | Create from CSV row, category listing from the same row |

21 requests in the collection. A full `npm test` executes 25 requests and 50 assertions: 19 requests in folders 01 to 04, then 6 requests from the three CSV rows.

## Not covered

- The other DummyJSON resources: users, carts, posts, todos, quotes, recipes.
- Token expiry and refresh. `refreshToken` is returned by login but nothing uses it.
- Rate limiting, load and response time budgets.
- The HTML part of the site, including the custom 404 page.

## Expected results

| Request | Expected |
| --- | --- |
| Login - valid credentials | 200, `accessToken` is a non-empty string |
| Get current user - no token | 401, `Access Token is required` |
| Get current user - cookie only | 200, the user the cookie belongs to |
| Get current user - bearer token | 200, same user; the login cookie is cleared first, so the header alone is what gets checked |
| Login - wrong password | 400, `Invalid credentials`, no token |
| List products - first page | 200, 10 products, `skip` 0, `total` above 10 |
| Get a single product | 200, id matches the requested one |
| Second page skips the first | 200, `skip` 10, 10 products, none of the ids were on the first page |
| Search products | 200, between 1 and 5 products, `total` not below the returned count |
| Create product | 201, echoes title, price and stock |
| Replace product | 200, new title and price |
| Update price only | 200, price 42, same id |
| Delete product | 200, `isDeleted` true, `deletedOn` present |
| Product that does not exist | 404, message names the id |
| Invalid limit | 400, message mentions `limit` |
| Login without credentials | 400, `Username and password required` |
| Bad token | 401, `Invalid/Expired Token!` |
| Malformed token | error message `invalid token`, code 401 or 500 (see notes) |
| Created product is not in the catalogue | 404, message names the created id |
| Create product from row | 201, echoes the CSV values as numbers and strings |
| Category from row exists | 200, every product in the response has that category |

## Problems found

Two are written up in `bug-reports.md`: a malformed token answering 500 instead of 4xx (API-01), and write endpoints accepting requests with no token (API-02).

## How a run is put together

- `npm run test:collection` runs folders 01 to 04 in order.
- `npm run test:data` runs folder 05 three times, once per row of `postman/data/products.csv`.
- The environment file holds `baseUrl`, the demo credentials and `productId`; the run fills `accessToken`, `userId` and `createdId`.
- Reports are written to `reports/` and are not committed.
