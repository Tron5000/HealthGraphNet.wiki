The AccessTokenManager is used to initialize an Oauth2 authorization token, while retrieval from the UsersEndpoint yields Uri paths to each of the various endpoints in the HealthGraph API.  Before performing operations on any endpoints in HealthGraphNet be sure to initialize AccessTokenManager and a UsersModel as detailed below.

## AccessTokenManager
First, register your application with the HealthGraph API (http://developer.runkeeper.com/healthgraph/getting-started). This will assign you a ClientId & ClientSecret. Hold onto these values along with the RequestUri you specified during the registration process. If the user has authorized your app and you already have an Access Token then simply initialize the AccessTokenManager like this:

```csharp
var tokenManager = new AccessTokenManager(CLIENT_ID, CLIENT_SECRET, REQUEST_URI, ACCESS_TOKEN);
```

If you don't have an Access Token, obtain an auth code from the HealthGraph authorization endpoint. Using this code, the AccessTokenManager will be used to initialize an OAuth2 Access Token as follows:

```csharp
var tokenManager = new AccessTokenManager(CLIENT_ID, CLIENT_SECRET, REQUEST_URI);
tokenManager.InitAccessToken(AUTH_CODE);
```

After you have initialized an Access Token, it's a good idea to store it so you can avoid the initialization call in the future.

```csharp
string accessTokenToStore = tokenManager.Token.AccessToken;
```

Note: You can also use the InitAccessTokenAsync method to initialize an Access Token asynchronously.

## UsersEndpoint


[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)