# Sprint Details

## Sprint 4 Goals:
1. Dynamically grab the tenant alias using the penpal iframe
2. Use Hubspot OAuth authentication when interacting with Hubpspot API
3. Use SaaSquatch auth0 authentication when interacting with the SaaSquatch API
4. Use a token for frontend authentication so the browser must be verified before adjusting config
5. Enforce a 1-1 relationship with Hubspot and SaaSquatch accounts

### Left to be completed:
1. SaaSquatch auth0
2. Database entry created after configuration is set
3. Webhooks respond to configuration
4. Switch SaaSquatch backend calls to GraphQL

### Completed
1. Use Hubspot OAuth for Hubspot API calls
2. Grab tenant alias from iframe
3. DB schema is one-to-one
4. Frontend uses a token to differentiate between browsers
5. Grab the OAuth key from the database

## Sprint 3 Goals:
### Goals ordered by priority:

1. Move integration frontend into iframe in SaaSquatch integration pane
2. Enable/Disable between Hubspot <-> SaaSquatch using configuration settings
3. Move frontend configuration pages into Storybook with Gherkin specs

We want to be able to present Logan a vertical slice of the integration. The vertical slice requires:
* Frontend UI in the iframe on SaaSquatch
* Application is deployed to Heroku
* Backend respects the main configuration options: syncing Hubspot -> SaaSquatch and Hubspot <- SaaSquatch
* Backend syncs by responding to a webhook
* Backend syncs when the integration is enabled
* OAuth is used for retrieving data instead of the API keys

For marking we also want to be able to run the three user stories given at the beginning.

## Sprint 2 Goals:
### Goals ordered by priority:

1. Setup testing for the Sprint
2. Move front end into Storybook accompanied by feature files using Gherkin syntax
3. When contact/user is created in Hubspot/SaaSquatch then they are created in the opposite application
4. Synchronisation between Hubspot/SaaSquatch can be enabled/disabled

### What has been completed:
1. Setup testing for the Sprint
* `jest-cucumber` is setup for writing tests
* Currently there are tests for backend and frontend
2. Move front end into Storybook accompanied by feature files using Gherkin syntax
3. When contact/user is created in Hubspot/SaaSquatch then they are created in the opposite application
* Able to react to incoming webhooks
4. Synchronisation between Hubspot/SaaSquatch can be enabled/disabled
* Endpoints created for GET and POST requests for configuration