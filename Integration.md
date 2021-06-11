# Introduction

The SaaSquatch-Hubspot-integration is an integration inside of SaaSquach for linking to a user's Hubspot account.
A layout of the integration can be found [here](https://drive.google.com/file/d/14eH460EgXbhkJERpOoTa2ar0oga1tPZV/view?usp=sharing)

# Features
User stories for features are available in the `/features` directory as Cucumber feature files.

# Frontend
[Frontend Mockups](https://www.figma.com/file/zPnGUrY5a53VoKfIiK5PKI/Login?node-id=0%3A1)
* React
* Typescript

# Backend
* Node.js
* Express
* Typescript

For sending http/https requests:
* Axios

# OAuth

### Connecting to Hubspot
The user must give the integration permission to make authenticated API requests to their Hubspot account. To do this the user:

0. Enable Hubspot integration inside SaaSquatch
1. User signs in to Hubspot from the SaaSquatch integration page
2. Chooses the Hubspot account they want to allow the integration to access 
4. Verifies that they agree with the integration accessing their account in Husbpot
5. TBD: Where the user is redirected. 

After a user has authorized the integration to access their account the following takes place:
The integration stores an access token and a refresh token. The access token is used by the integration to make authenticated API calls to Hubspot and expires after 6 hours. The refresh token is used by the integration to get new access tokens. The refresh token can be used to get new access tokens indefinitely until the integration is uninstalled by the user from their Hubspot account.   


### Connecting to SaaSquatch
The user must give the integration permisstion to access SaaSquatch. To do this the user:

1. Enable the integration in SaaSquatch integrations

Now the integration can use the client id and client secret to obtain access tokens.

## Disconnecting from Hubspot 
A user can disconnect the integration from their Hubspot account. See [How to uninstall integration from Hubspot](https://knowledge.hubspot.com/integrations/how-do-i-uninstall-an-integration-in-hubspot#:~:text=In%20your%20HubSpot%20account%2C%20click,dropdown%20menu%20and%20select%20Disconnect.)

Disconnecting the integration from Hubspot has the following implications:

1. The refresh token stored by the integration is revoked and can't be used to receive new access tokens. 
2. The current access token can continue to be used to make authenticated API calls to Hubspot. 

# Testing
* Cucumber