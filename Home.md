# Welcome to the SaaSquatch-HubSpot-integration wiki!
The Wiki contains details about the integrations functionality and our processes.

## Sprint 4 Goals:
1. Dynamically grab the tenant alias using the penpal iframe
2. Use Hubspot OAuth authentication when interacting with Hubpspot API
3. Use SaaSquatch auth0 authentication when interacting with the SaaSquatch API
4. Use a token for frontend authentication so the browser must be verified before adjusting config
5. Enforce a 1-1 relationship with Hubspot and SaaSquatch accounts

## Sprint 3 Goals:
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

### What Has Been Completed


## Sprint 2 Goals:
Goals ordered by priority:

1. Setup testing for the Sprint
2. Move front end into Storybook accompanied by feature files using Gherkin syntax
3. When contact/user is created in Hubspot/SaaSquatch then they are created in the opposite application
4. Synchronisation between Hubspot/SaaSquatch can be enabled/disabled

What has been completed:
1. Setup testing for the Sprint
* `jest-cucumber` is setup for writing tests
* Currently there are tests for backend and frontend
2. Move front end into Storybook accompanied by feature files using Gherkin syntax
3. When contact/user is created in Hubspot/SaaSquatch then they are created in the opposite application
* Able to react to incoming webhooks
4. Synchronisation between Hubspot/SaaSquatch can be enabled/disabled
* Endpoints created for GET and POST requests for configuration

## Integrations
Contains the following topics:
* [Features](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#features)
* [Technologies](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#technologies)
* [Frontend](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#frontend)
* [Backend](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#backend)
* [Oauth](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#oauth)
* [Testing](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Integration#testing)

## Processes
Contains the following topics:
* [Demo](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#demo)
* [Writing Trello Cards](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#writing-trello-cards)
* [Ticket Estimation](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#ticket-estimation)
* [Writing Agile Tickets](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#writing-agile-tickets-1)
* [Pull Requests](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#pull-requests)
* [Git Branching Model](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#git-branching-model)
* [Stand up](https://github.com/SENG499-team-2/SaaSquatch-HubSpot-integration/wiki/Processes#stand-up)

