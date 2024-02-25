Both the server (`./src/server`) and the client (`./src/client`) have their own separate [prettier](https://prettier.io/) and [eslint](https://eslint.org/) configurations.

For each of these modules, scripts have been added to lint and format the code.

For linting (eslint):
- `npm run lint` - runs eslint against the code.
- `npm run lint:fix` - runs eslint with the `--fix` flag

For formatting (prettier):
- `npm run prettier` - runs prettier against the codebase to identify formatting issues.
- `npm run prettier:fix` - runs prettier with the `--write` flag to fix formatting issues.

For both:
- `npm run preflight` runs both eslint and prettier against the codebase.
- `npm run preflight:fix` runs both eslint and prettier against the codebase and fixes any automatically fixable issues.


It is suggested that you run `npm run preflight` and the accompanying `npm run preflight:fix` resolving any issues prior to opening a pull request.