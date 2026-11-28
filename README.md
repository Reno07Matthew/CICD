# CICD

A minimal Express app used to practise continuous integration with GitHub Actions.

## What CI does

`.github/workflows/ci.yaml` runs on every push and pull request to `main`:

1. Check out the code and set up Node.js 24
2. `npm ci` to install exact locked dependencies
3. `npm run format:check` (Prettier) to fail on unformatted code
4. `npm test` (Jest + Supertest) to call `GET /` and check the response

## Run locally

```bash
npm ci
npm test     # run the test suite
npm start    # http://localhost:3000
```

## Files

| File | Purpose |
|---|---|
| `app.js` | Express app (exported for tests) |
| `server.js` | Starts the app on port 3000 |
| `app.test.js` | Supertest test for `GET /` |
| `.prettierrc` | Formatting rules checked in CI |
