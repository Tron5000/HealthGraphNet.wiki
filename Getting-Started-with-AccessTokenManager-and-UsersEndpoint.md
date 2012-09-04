The AccessTokenManager is used to initialize an Oauth2 authorization token, while retrieval from the UsersEndpoint yields Uri paths to each of the various endpoints in the HealthGraph API.  Before performing operations on any endpoints in HealthGraphNet be sure to initialize AccessTokenManager and a UsersModel as detailed below.

## AccessTokenManager
First, register your application with the HealthGraph API (http://developer.runkeeper.com/healthgraph/getting-started). This will assign you a ClientId & ClientSecret. Hold onto these values along with the RequestUri you specified during the registration process. If the user has already authorized your app and you already have an Access Token then simply initialize the AccessTokenManager like this:

```csharp
var tokenManager = new AccessTokenManager(CLIENT_ID, CLIENT_SECRET, REQUEST_URI, ACCESS_TOKEN);`
```

If you don't have an Access Token, obtain an auth code from the HealthGraph authorization endpoint. Using this code, the AccessTokenManager will be used to initialize an OAuth2 access token as follows:

```csharp
var tokenManager = new AccessTokenManager(CLIENT_ID, CLIENT_SECRET, REQUEST_URI);
tokenManager.InitAccessToken(AUTH_CODE);
```

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)