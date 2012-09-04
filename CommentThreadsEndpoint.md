The [comment threads](http://developer.runkeeper.com/healthgraph/comments) endpoint contains remarks left by other users on an activity.

## Create a Comment

```csharp
var newComment = new CommentsNewModel
{
    Comment = "Way to go!"
};
var commentRequest = new CommentThreadsEndpoint(tokenManager);
commentRequest.CreateComment(newComment, uriOfCommentThread);
```

Note: The CreateCommentAsync method is available to create comment data asynchronously.

## Retrieve a Comment Thread

```csharp
var commentThread = commentRequest.GetCommentThread(uriOfCommentThread);
```

Note: The GetCommentThreadAsync method is available to retrieve comment thread data asynchronously.

[<< Back to Wiki Home](https://github.com/Tron5000/HealthGraphNet/wiki)