The [profile](http://developer.runkeeper.com/healthgraph/profile) endpoint is used to interact with a user's identity, geographical location and fitness goals.

## Retrieve Profile

```csharp
var profileRequest = new ProfileEndpoint(tokenManager, user);
var profile = profileRequest.GetProfile();
```

Note: The GetProfileAsync method is available to retrieve profile data asynchronously.

## Update Profile

```csharp
profile.AthleteType = "Hiker";
profile = profileRequest.UpdateProfile(profile);
```

Note: The UpdateProfileAsync method is available to update profile data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)