The [diabetes measurement](http://developer.runkeeper.com/healthgraph/diabetes) endpoint describes statistics about a user's blood glucose and hormone levels.

## Create a Diabetes Measurement
```csharp
var weightNew = new WeightNewModel
{
    Timestamp = DateTime.Now,
    Weight = 86.1826,
    PostToFacebook = false,
    PostToTwitter = false
};
var weightRequest = new WeightEndpoint(tokenManager, user);
var uriOfWeight = weightRequest.CreateWeight(weightNew);
```

Note: The CreateMeasurementAsync method is available to create diabetes measurement data asynchronously.

## Retrieve Weight Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent weight measurement first. 

```csharp
var weightPage =  weightRequest.GetFeedPage(); 
```

Note: The GetFeedPageAsync method is available to retrieve weight feed data asynchronously.

## Retrieve a Weight

```csharp
var weightDetail = weightRequest.GetWeight(uriOfWeight); 
```

Note: The GetWeightAsync method is available to retrieve weight data asynchronously.

## Update a Weight

```csharp
weightDetail.Weight = 90;
weightDetail = weightRequest.UpdateWeight(weightDetail);
```

Note: The UpdateWeightAsync method is available to update weight data asynchronously.

## Delete a Weight
 
```csharp
weightRequest.DeleteWeight(uriOfWeight);
```

Note: The DeleteWeightAsync method is available to delete weight data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)