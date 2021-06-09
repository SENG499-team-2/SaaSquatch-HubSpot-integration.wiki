# Introduction

The SaaSquatch-Hubspot-integration is an integration inside of SaaSquach for linking to a user's Hubspot account.
A layout of the integration can be found [here](https://drive.google.com/file/d/14eH460EgXbhkJERpOoTa2ar0oga1tPZV/view?usp=sharing)

# Features
User stories for features are available in the `/features` directory as Cucumber feature files.

# Technologies

## Frontend
* React
* Typescript

## Backend
* Node.js
* Express
* Typescript

For sending http/https requests:
* Axios

## OAuth

### Connecting to Hubspot
The user must give the integration permission to access their Hubspot account. To do this the user:

1. Opens the Hubspot sign-in page from SaaSquatch integrations
2. Signs in to their Hubspot account
3. Chooses what accounts they want to allow the integration to access
4. Is then redirected to the specified page

After a user has authenticated the SaaSquatch integration, the integration stores a token. The token is used for authentication and expires every 6 hours. If the user revokes the integrations access, then the token will fail to be refreshed the next time it expires.

### Connecting to SaaSquatch
The user must give the integration permisstion to access SaaSquatch. To do this the user:

1. Enable the integration in SaaSquatch integrations

Now the integration can use the client id and client secret to obtain access tokens.

## Testing
* Cucumber