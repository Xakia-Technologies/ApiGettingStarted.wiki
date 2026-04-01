This is a quickstart guide to get you up and running with the basics of interacting with the Xakia Public API.

The Xakia Public API is a set of HTTPS endpoints that allow you to programmatically interact with matter and intake data in a Xakia location.

# Authentication
The Xakia Public API uses OAuth 2.0 with JWT bearer tokens. Clients obtain access tokens from the Xakia token server and then present the access token with each API request.

To obtain an access token, you need to use the OAuth 2.0 client credentials flow with the client id and client secret provided in the steps above.

For example, you can use the following HTTPS request to obtain an access token:

POST https://login.xakiatech.com/connect/token

Content-Type: application/x-www-form-urlencoded

client_id=<your-client-id>&
client_secret=<your-client-secret>&
grant_type=client_credentials 

The response will include an access token. The access token must be included in the request in the authorization header.
Authorization: Bearer <accessToken>


## Tenant data
All calls to the Xakia Public API require the following headers to be included in the request. These values can be located in Xakia Admin UI in the developers section.

`x-xa-tenant` - this value identifies the tenant or company that your application is trying to access.

`x-xa-location` - this value identifies the company location that your application is trying to access.