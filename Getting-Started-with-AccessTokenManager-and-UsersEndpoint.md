# **DEPRECATED**
# The information on this page is valid for 1.0 version of HealthGraphNet! Documentation for the new 2.0 version is coming soon.

Before performing operations on any endpoints in the HealthGraphNet library be sure to initialize AccessTokenManager and a UsersModel objects as detailed below.

## AccessTokenManager
First, [register your application](http://developer.runkeeper.com/healthgraph/getting-started) with the HealthGraph API. This will assign you a ClientId & ClientSecret. Hold onto these values along with the RequestUri you specified during the registration process. If the user has authorized your app and you already have an Access Token then simply initialize the AccessTokenManager like this:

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

Note: The InitAccessTokenAsync method is available if you need to initialize an Access Token asynchronously.

## UsersEndpoint
The HealthGraph API specifies that [no assumptions should be made about uris](http://developer.runkeeper.com/healthgraph/overview#navigating-healthgraph).  They are subject to change.  To that end, HealthGraph offers a [users](http://developer.runkeeper.com/healthgraph/users) endpoint to describe the current uris for interacting with subjects in the api.  The UsersModel can be populated with these uris as follows:

```csharp
var userRequest = new UsersEndpoint(tokenManager);
var user = userRequest.GetUser();
```

Note: The GetUserAsync method is available if you need to populate the UsersModel asynchronously.

## Ready to Go!
Now that we are properly authorized (AccessTokenManager) and know where the endpoints in the HealthGraph API are located (UsersModel), we are ready to proceed.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)