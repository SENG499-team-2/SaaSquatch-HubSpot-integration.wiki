# File and Directory Descriptions

## Directories

### /
Contains:
* `build` our build directory
* `features` contains feature files related to the backend
* `frontend` contains files related to the frontend
* `src` contains src files for the backend
* `.husky` used for the [Husky](https://basarat.gitbook.io/typescript/intro-2/husky) tool

### /src
* `integration` contains various controllers related to interacting with Hubspot and SaaSquatch apis
* `jest` contains a file for setting environment variables in jest
* `mock` contains files with values for creating mock requests
* `routes` containe files with various routes for the REST api
* `test` contains unit test files executed using jest-cucumber
* `Types` contains payload schemas

### /frontend
Contains:
* `public` contains assets used in the web pages
* `src` contains files and folders related to the react components
* `.storybook` contains files necessary for running storybook

### /frontend/src
* `assets` contains assets for react components
* `components` contains react components for the frontend
* `features` contains `.feature` files for frontend functionality
* `gherkin-add-on` contains files for adding Gherkin specs in Storybook
* `stories` contains stories of components for storybook
* `test` contains test files for unit testing
* `types` contains files used for typing

## Files
This section discusses key files in the project and their role in the integration.
Files such as `package.json` and `.gitignore` are not included as their functionality is related to tools not the integration itself.

### /
* `/production-build.sh` used for deployment to heroku
* `/verify_build.sh` verifies the build by removing all node_modules, reinstalling them, running unit tests, and then deploying the build locally

## /src
* `database.ts` contains function definitions for the firebase application
* `index.ts` the main entry point for our REST api
