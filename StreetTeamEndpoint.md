The [street team](http://developer.runkeeper.com/healthgraph/street-team) endpoint is a collection of users that help motivate eachother.

## Create a Street Team Invitation
```csharp
var streetTeamRequest = new StreetTeamEndpoint(tokenManager, user);
var uriOfStreetTeam = streetTeamRequest.CreateTeamInvitation(userIDToInvite);
```

Note: The CreateTeamInvitationAsync method is available to create a street team invitation asynchronously.

## Retrieve Street Team Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recently added street team member first. 

```csharp 
var streetTeamPage = streetTeamRequest.GetFeedPage();
```

Note: The GetFeedPageAsync method is available to retrieve street team feed data asynchronously.

## Retrieve a Street Team Member

```csharp
var streetTeamDetail = streetTeamRequest.GetStreetTeam(uriOfStreetTeam); 
```

Note: The GetStreetTeamAsync method is available to retrieve a street team member asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)