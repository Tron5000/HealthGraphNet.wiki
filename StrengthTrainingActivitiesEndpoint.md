The [strength training activities](http://developer.runkeeper.com/healthgraph/strength-training) endpoint describes the user's strength-related workout activities.

## Create a Strength Training Activity
```csharp
var strengthTrainingNew = new StrengthTrainingActivitiesNewModel
{
    StartTime = DateTime.Now,
    Notes = "Good exercise.",
    TotalCalories = 100,
    Exercises = new List<ExercisesModel>
    {
        new ExercisesModel
        {
            PrimaryType = "Barbell Curl",
            PrimaryMuscleGroup = "Arms",
            Sets = new List<SetsModel>
            {
                new SetsModel
                {
                    Weight = 100,
                    Repetitions = 2
                }
            }
        }
    },
    PostToFacebook = false,
    PostToTwitter = false
};
var strengthTrainingRequest = new StrengthTrainingActivitiesEndpoint(tokenManager, user);
var uriOfStrengthTraining = strengthTrainingRequest.CreateActivity(strengthTrainingNew);
```

Note: The CreateActivityAsync method is available to create strength training activities asynchronously.

## Retrieve Strength Training Activities Feed

A paged feed is available for browsing.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent strength training activity first. 

```csharp
var activitiesPage = strengthTrainingRequest.GetFeedPage();
```

Note: The GetFeedPageAsync method is available to retrieve strength training activity feed data asynchronously.

## Retrieve a Strength Training Activity

```csharp
var activitiesDetail = strengthTrainingRequest.GetActivity(uriOfStrengthTraining);
```

Note: The GetActivityAsync method is available to retrieve strength training activities data asynchronously.

## Update a Strength Training Activity

```csharp
activitiesDetail.TotalCalories = 200;
activitiesDetail = strengthTrainingRequest.UpdateActivity(activitiesDetail);
```

Note: The UpdateActivityAsync method is available to update strength training activities data asynchronously.

## Delete a Strength Training Activity
 
```csharp
strengthTrainingRequest.DeleteActivity(uriOfStrengthTraining);
```

Note: The DeleteActivityAsync method is available to delete strength training activities data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)