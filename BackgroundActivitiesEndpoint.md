The [background activities](http://developer.runkeeper.com/healthgraph/background-activities) endpoint describes physical activity that occurs normally throughout the day, such has calories burned or total steps taken.

## Create a Background Activity
```csharp
var backgroundNew = new BackgroundActivitiesNewModel
{
    Timestamp = DateTime.Now,
    Steps = 500,
    PostToFacebook = false,
    PostToTwitter = false
};
var backgroundActivitiesRequest = new BackgroundActivitiesEndpoint(tokenManager, user);
var uriOfBackground = backgroundActivitiesRequest.CreateActivity(backgroundNew); 
```

Note: The CreateActivityAsync method is available to create background activities data asynchronously.

## Retrieve Background Activities Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent background activity measurement first. 

```csharp
var backgroundPage = backgroundActivitiesRequest.GetFeedPage(); 
```

Note: The GetFeedPageAsync method is available to retrieve background activity feed data asynchronously.

## Retrieve a Background Activity

```csharp
var backgroundDetail = backgroundActivitiesRequest.GetActivity(uriOfBackground); 
```

Note: The GetActivityAsync method is available to retrieve background activities data asynchronously.

## Update a Background Activity

```csharp
backgroundDetail.CaloriesBurned = 100;
backgroundDetail = backgroundActivitiesRequest.UpdateActivity(backgroundDetail);
```

Note: The UpdateActivityAsync method is available to update background activities data asynchronously.

## Delete a Background Activity
 
```csharp
backgroundActivitiesRequest.DeleteActivity(uriOfBackground);
```

Note: The DeleteActivityAsync method is available to delete background activities data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)