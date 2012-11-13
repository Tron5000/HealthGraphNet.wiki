HealthGraphNet is a .NET library for interacting with the Runkeeper HealthGraph API.  The library is mainly comprised of "endpoint" and "model" classes.  Each endpoint class aligns itself with a subject in the HealthGraph API (eg. Fitness Activities, Weight, etc), while model classes are strongly-typed representations of the data flow to and from these endpoints.  Each endpoint implements one or more operations that affect the associated models (eg. retrieval, creation, update, delete, etc).  For the sake of flexibility, these operations are available in synchronous and asynchronous flavors.

To read more about the HealthGraph API [click here](http://developer.runkeeper.com/).

For additional information please refer to this [blog post](http://spinningtheweb.blogspot.com/2012/11/healthgraphnet-net-library-for.html).

## Requirements and Installation
HealthGraphNet has been tested on **.NET 4** and ~~**MonoTouch**~~ (full MonoTouch support is still being worked on) and depends on both [Json.NET](http://json.codeplex.com/) and [RestSharp](http://restsharp.org/) libraries.  Binaries for these two dependencies (specific to the .NET and MonoTouch runtimes) may be located in the /Lib/ directory of this project.  If you're using Visual Studio, you may find it easiest to simply [download the HealthGraphNet package on NuGet](https://nuget.org/packages/HealthGraphNet). 

## Browse the Endpoints
* [Getting Started with AccessTokenManager and UsersEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/Getting-Started-with-AccessTokenManager-and-UsersEndpoint)
* [ProfileEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/ProfileEndpoint)
* [SettingsEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/SettingsEndpoint)
* [FitnessActivitiesEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/FitnessActivitiesEndpoint)
* [StrengthTrainingActivitiesEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/StrengthTrainingActivitiesEndpoint)
* [BackgroundActivitiesEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/BackgroundActivitiesEndpoint)
* [SleepEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/SleepEndpoint)
* [NutritionEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/NutritionEndpoint)
* [WeightEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/WeightEndpoint)
* [GeneralMeasurementsEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/GeneralMeasurementsEndpoint)
* [DiabetesMeasurementsEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/DiabetesMeasurementsEndpoint)
* [RecordsEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/RecordsEndpoint)
* [StreetTeamEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/StreetTeamEndpoint)
* [CommentThreadsEndpoint](https://github.com/Tron5000/HealthGraphNet/wiki/CommentThreadsEndpoint)

## Standing on the Shoulders of Giants
HealthGraphNet makes use of the following outstanding open source projects:
* [RestSharp](http://restsharp.org/)
* [Json.NET](http://json.codeplex.com/)
* [Moq](http://code.google.com/p/moq/)
* [NUnit](http://www.nunit.org/)