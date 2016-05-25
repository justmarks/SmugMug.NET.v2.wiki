There are two forms of authentication when working with SmugMug: Anonymous and OAuth.  All APIs exist in the ISmugMugAPI interface and you can instantiate the SmugMugAPI object using either anonymous or oauth credentials.

# Anonymous authentication
Anonymous authentication allows read only access to public albums; all create, update and delete APIs will fail.

Anonymous authentication is pretty simple to initialize, though you still need a [client key from SmugMug](https://api.smugmug.com/api/developer/apply)

`OAuthCredentials oAuthCredentials = new OAuthCredentials(CONSUMER_KEY); // CONSUMER_KEY is the API Key received from SmugMug
SmugMugAPI apiAnonymous = new SmugMugAPI(LoginType.Anonymous, new OAuthCredentials(CONSUMER_KEY));`

# OAuth authentication
SmugMug currently supports [OAuth 1.0a](http://tools.ietf.org/html/rfc5849).  To learn more about OAuth, checkout [this guide](http://www.cubrid.org/blog/dev-platform/dancing-with-oauth-understanding-how-authorization-works/).

All APIs (get, create, update, and delete) will work when using OAuth but you still need the appropriate permissions for a given user's account, folder, album, etc.

`OAuthCredentials oAuthCredentials = new OAuthCredentials(CONSUMER_KEY, CONSUMER_SECRET, oauth_token, oauth_token_secret);
SmugMugAPI apiOAuth = new SmugMugAPI(LoginType.OAuth, oAuthCredentials);`