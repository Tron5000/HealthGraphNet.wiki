The [settings](http://developer.runkeeper.com/healthgraph/settings) endpoint describes a user's sharing and display preferences.

## Retrieve Settings

```csharp
var settingsRequest = new SettingsEndpoint(tokenManager, user);
var settings = settingsRequest.GetSettings();
```

Note: The GetSettingsAsync method is available to retrieve settings data asynchronously.

## Update Settings

```csharp
settings.FirstDayOfWeek = "Monday";
settings = settingsRequest.UpdateSettings(settings);
```

Note: The UpdateSettingsAsync method is available to update settings data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)