# Changelog

## 0.1.1

### Security

- Stopped tracking `backend/.env` and `website_client/src/.env`. Ignore `.env*` and keep `.env.example`. Added `backend/.env.example` with placeholder keys for `PORT`, `M_USERNAME`, `M_PASSWORD`, and `M_DBNAME`. The API already loads those values through `dotenv`.
- Backend dependency upgrades to patched releases: `express` 4.22.3 (with `proxy-addr` 2.0.8), `mongoose` 9.13.4 (MongoDB Node driver 7.9.x), `cookie-parser` 1.4.7, and `morgan` 1.12.1. Dropped the deprecated `useNewUrlParser` and `useUnifiedTopology` connection options, which the patched driver does not accept. `npm audit` in `backend` reports no remaining vulnerabilities. Mongoose 7 and 8 still depend on a MongoDB driver older than 7.8.0, so clearing that advisory required the 9.x release.
- Client dependency upgrades: `react-router-dom` 7.18.7, plus non-breaking transitive updates from `npm audit fix`. Jest maps `react-router/dom` and provides `TextEncoder` so the test runner can load the patched router. Yarn is pinned to `bfj` 7.0.2 so a fresh install does not pull `jsonpath`'s vulnerable `underscore`.
- `handsontable` stays on 13.x. The patched 19.0.0 release rejects the app's `non-commercial-and-evaluation` license key and replaces the grid with a license error. `react-scripts` stays on 5.0.1, the latest published release. `npm audit` only suggests `react-scripts@0.0.0`, which is not an installable fix, so Create React App was not replaced.

The database password that was previously committed is still in git history. Rotate it in MongoDB Atlas. History cleanup was not done in this change.
