The [sleep](http://developer.runkeeper.com/healthgraph/sleep) endpoint describes sleep statistics such as the length of time spent in various stages of sleep and the number of times awoken during the night for a user.

## Create Sleep
```csharp
var sleepNew = new SleepNewModel
{
    Timestamp = DateTime.Now,
    TimesWoken = 3,
    PostToTwitter = false,
    PostToFacebook = false
};
var sleepRequest = new SleepEndpoint(tokenManager, user);
var uriOfSleep = sleepRequest.CreateSleep(sleepNew);
```

Note: The CreateSleepAsync method is available to create sleep data asynchronously.

## Retrieve Sleep Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent sleep measurement first. 

```csharp
var sleepPage = sleepRequest.GetFeedPage(); 
```

Note: The GetFeedPageAsync method is available to retrieve sleep feed data asynchronously.

## Retrieve Sleep

```csharp
var sleepDetail = sleepRequest.GetSleep(uriOfSleep); 
```

Note: The GetSleepAsync method is available to retrieve sleep data asynchronously.

## Update Sleep

```csharp
weightDetail.Weight = 90;
weightDetail = weightRequest.UpdateWeight(weightDetail);
```

Note: The UpdateSleepAsync method is available to update sleep data asynchronously.

## Delete Sleep
 
```csharp
sleepRequest.DeleteSleep(uriOfSleep);
```

Note: The DeleteSleepAsync method is available to delete sleep data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)