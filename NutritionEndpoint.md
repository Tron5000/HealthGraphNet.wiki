The [nutrition](http://developer.runkeeper.com/healthgraph/nutrition) endpoint captures statistics about a user’s diet.

## Create Nutrition
```csharp
var nutritionNew = new NutritionNewModel
{
    Timestamp = DateTime.Now,
    Calories = 100,
    PostToFacebook = false,
    PostToTwitter = false
};
var nutritionRequest = new NutritionEndpoint(tokenManager, user);
var uriOfNutrition = nutritionRequest.CreateNutrition(nutritionNew);
```

Note: The CreateNutritionAsync method is available to create nutrition data asynchronously.

## Retrieve Nutrition Feed

A paged feed is available.  Optional parameters specify page, page size and date information.  By default, the feed is ordered to show the most recent nutrition measurement first. 

```csharp
var nutritionPage = nutritionRequest.GetFeedPage(); 
```

Note: The GetFeedPageAsync method is available to retrieve nutrition feed data asynchronously.

## Retrieve Nutrition

```csharp
var nutritionDetail = nutritionRequest.GetNutrition(uriOfNutrition);
```

Note: The GetNutritionAsync method is available to retrieve nutrition data asynchronously.

## Update Nutrition

```csharp
nutritionDetail.Calories = 90;
nutritionDetail = nutritionRequest.UpdateNutrition(nutritionDetail);
```

Note: The UpdateNutritionAsync method is available to update nutrition data asynchronously.

## Delete Nutrition
 
```csharp
nutritionRequest.DeleteNutrition(uriOfNutrition);
```

Note: The DeleteNutritionAsync method is available to delete nutrition data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)