# DummyJSON API tests

Postman collection and Newman runner for the public [DummyJSON](https://dummyjson.com) API. It covers authentication, product reads, product writes, error responses and a data driven folder, and it runs in GitHub Actions on every push.

## Requirements

Node 18 or newer.

## Run it

```bash
npm install
npm test
```

`npm test` makes two runs:

- the collection, folders 01 to 04
- the data driven folder, once per row of `postman/data/products.csv`

Both write an HTML report: `reports/api-report.html` and `reports/data-driven-report.html`.

Single runs:

```bash
npm run test:collection
npm run test:data
```

One folder only:

```bash
npx newman run postman/dummyjson.postman_collection.json \
  -e postman/env/dummyjson.postman_environment.json \
  --folder "02 Products - read"
```

## What is covered

- Login with valid credentials, a wrong password and an empty body. `/auth/me` with no token, with the bearer token, with the cookie the login sets, with a wrong token and with a malformed one. The requests that send a token clear the login cookie first, so a pass cannot come from the session cookie.
- Product list with paging, a single product, search and a category listing. The second page is checked against the ids from the first page, so a paging call that ignores `skip` fails.
- Create, PUT, PATCH and DELETE on a seed product.
- Error responses: 404 for an unknown product, 400 for an invalid `limit`, and the id returned by create that cannot be fetched afterwards.

Requests sit in five folders: `01 Auth`, `02 Products - read`, `03 Products - write`, `04 Error handling`, `05 Data driven`.

## Read this before the tests

DummyJSON is a mock API, so some endpoints only pretend to write. `POST /products/add` echoes the object and stores nothing, `DELETE` marks the product deleted while `GET` still returns it, and `PUT` merges fields instead of replacing the object. The tests assert what the API actually does. `docs/exploratory-notes.md` has the full list of what I found, and `docs/bug-reports.md` has the two problems I reported: a malformed token answering 500, and write endpoints accepting requests with no token.

## Folder order

Folders 01 to 04 are meant to run in order. `01 Auth` writes `accessToken` to the environment, `02 Products - read` writes the first page ids that the paging request compares against, and `03 Products - write` writes `createdId`, which `04 Error handling` reads. Running `03` or `04` alone on a fresh environment will fail on those variables.

## Credentials

The login uses the demo account published in the DummyJSON docs (`emilys` / `emilyspass`). No real account, token or secret is in the repository. `accessToken`, `userId` and `createdId` are filled during the run.

## CI

`.github/workflows/api-tests.yml` runs `npm test` on push and pull request, and uploads the HTML reports as a build artifact.
