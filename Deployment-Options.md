## Standard build
command = `next build`
* Produces optimized production bundles and server-side app: Requires NodeJS server.
* Pages are pre-rendered (if possible) but NodeJS server is required for API routes, server-side pages revalidations
* Re-deploy needed if code changes or you don't use revalidations and need page updates.

## Full Static Build
command = `next export`
* Produces 100% static app (HTML, CSS, JS): No NodeJS server required.
* Doesn't work if your app uses API routes, server-side pages or wants to use page revalidations
* Re-deploy needed for all code and content changes.

## Deployment Steps & Considerations
* Add page metadata, optimize code, remove, unnecessary dependencies.
* Use environment variables for variable data (ex. database credentials, API keys...).
* Do a test build and test the production-ready app locally or on some test server.
* Deploy