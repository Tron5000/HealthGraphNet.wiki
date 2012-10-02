The [diabetes measurement](http://developer.runkeeper.com/healthgraph/diabetes) endpoint describes statistics about a user's blood glucose and hormone levels.

## Create a Diabetes Measurement
```csharp
var measurementNew = new DiabetesMeasurementsNewModel
{
    Timestamp = DateTime.Now,
    Insulin = 100,
    PostToFacebook = false,
    PostToTwitter = false
};
var measurementRequest = new DiabetesMeasurementsEndpoint(tokenManager, user);
var uriOfMeasurement = measurementRequest.CreateMeasurement(measurementNew);
```

Note: The CreateMeasurementAsync method is available to create diabetes measurement data asynchronously.

## Retrieve Diabetes Measurement Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent diabetes measurement first. 

```csharp
var measurementPage = measurementRequest.GetFeedPage(); 
```

Note: The GetFeedPageAsync method is available to retrieve diabetes measurement feed data asynchronously.

## Retrieve a Diabetes Measurement

```csharp
var measurementDetail = measurementRequest.GetMeasurement(uriOfMeasurement);
```

Note: The GetMeasurementAsync method is available to retrieve diabetes measurement data asynchronously.

## Update a Diabetes Measurement

```csharp
measurementDetail.Triglyceride = 40;
measurementDetail = measurementRequest.UpdateMeasurement(measurementDetail);
```

Note: The UpdateMeasurementAsync method is available to update diabetes measurement data asynchronously.

## Delete a Diabetes Measurement
 
```csharp
measurementRequest.DeleteMeasurement(uriOfMeasurement);
```

Note: The DeleteMeasurementAsync method is available to delete diabetes measurement data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)