The [fitness activities](http://developer.runkeeper.com/healthgraph/fitness-activities) endpoint describes the user's cardio-related fitness activities.

## Create a Fitness Activity
```csharp
var newActivity = new FitnessActivitiesNewModel
{
    Type = "Running",
    StartTime = DateTime.Now,
    Duration = 50,
    Notes = "Great run!"
};
var activitiesRequest = new FitnessActivitiesEndpoint(tokenManager, user);
var uriOfFitnessActivity = activitiesRequest.CreateActivity(newActivity); 
```

Note: The CreateActivityAsync method is available to create fitness activities asynchronously.

## Retrieve Fitness Activities Feed

There will likely be many fitness activities for any given user.  The feed separates them into separate pages for browsing to make retrieval over the network more responsive.  Optional parameters specify page, page size and date information.  By default, the feed is ordered by the most recent fitness activity. 

```csharp
var activitiesPage = activitiesRequest.GetFeedPage();
```

Note: The GetFeedPageAsync method is available to retrieve fitness activity feed data asynchronously.

## Retrieve a Fitness Activity

```csharp
var activitiesDetail = activitiesRequest.GetActivity(uriOfFitnessActivity); 
```

Note: The GetActivityAsync method is available to retrieve fitness activities data asynchronously.

## Update a Fitness Activity

```csharp
activitiesDetail.Type = "Hiking";
activitiesDetail = activitiesRequest.UpdateActivity(activitiesDetail);
```

Note: The UpdateActivityAsync method is available to update fitness activities data asynchronously.

## Delete a Fitness Activity
 
```csharp
activitiesRequest.DeleteActivity(uriOfFitnessActivity);
```

Note: The DeleteActivityAsync method is available to delete fitness activities data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)