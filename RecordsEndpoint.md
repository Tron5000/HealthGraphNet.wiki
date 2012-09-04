The [records](http://developer.runkeeper.com/healthgraph/records) endpoint indicates the user’s personal best activity.

## Retrieve Records Feed

```csharp
var recordsRequest = new RecordsEndpoint(tokenManager, user);
var recordItems = recordsRequest.GetRecordsFeed();
```

Note: The GetRecordsFeedAsync method is available to retrieve records data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)