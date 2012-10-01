The [general measurements](http://developer.runkeeper.com/healthgraph/general-measurements) endpoint describes statistics about a user that do not fit into any other category.

## Create a General Measurement
```csharp
var measurementNew = new GeneralMeasurementsNewModel
{
    Timestamp = DateTime.Now,
    RestingHeartrate = 100,
    PostToFacebook = false,
    PostToTwitter = false
};
var measurementRequest = new GeneralMeasurementsEndpoint(tokenManager, user);
var uriOfMeasurement = measurementRequest.CreateMeasurement(measurementNew);
```

Note: The CreateMeasurementAsync method is available to create general measurement data asynchronously.

## Retrieve General Measurement Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent general measurement first. 

```csharp
var measurementPage = measurementRequest.GetFeedPage();
```

Note: The GetFeedPageAsync method is available to retrieve general measurement feed data asynchronously.

## Retrieve a General Measurement

```csharp
var measurementDetail = measurementRequest.GetMeasurement(uriOfMeasurement); 
```

Note: The GetMeasurementAsync method is available to retrieve general measurement data asynchronously.

## Update a General Measurement

```csharp
measurementDetail.Testosterone = 100;
measurementDetail = measurementRequest.UpdateMeasurement(measurementDetail);
```

Note: The UpdateMeasurementAsync method is available to update general measurement data asynchronously.

## Delete a General Measurement
 
```csharp
measurementRequest.DeleteMeasurement(uriOfMeasurement);
```

Note: The DeleteMeasurementAsync method is available to delete general measurement data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)