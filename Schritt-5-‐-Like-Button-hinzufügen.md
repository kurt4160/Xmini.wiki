Unter jedem Tweet soll ein Button angezeigt werden. Neben dem Button die Anzahl der Likes für diesen Tweet.
Der Button soll den Tweet liken oder das Like entfernen wenn es bereist vom User geliked wurde.
Button in anderem Style und Text mit Like im Razor hinzufügen
```
<div>
    <button class="btn btn-secondary" @onclick="() => OnLikeTweetAsync(tweet)">Like</button>
    @((tweet.Likes?.Count) ?? 0)
</div>
```
Methode OnLikeTweet hinzufügen
```
private async Task OnLikeTweetAsync(Tweet tweet)
{
    ApplicationDbContext dbContext = await Factory.CreateDbContextAsync();
    var newLike = new Like
    {
        TweetId = tweet.Id,
        ApplicationUserId = _userId
    };
    // Prüfen, ob der Benutzer den Tweet bereits geliked hat
    var existingLike = await dbContext.Likes
        .FirstOrDefaultAsync(l => l.TweetId == tweet.Id && l.ApplicationUserId == _userId);
    if (existingLike != null)
    {
        // Like entfernen
        dbContext.Likes.Remove(existingLike);
    }
    else
    {
        // Neues Like hinzufügen
        dbContext.Likes.Add(newLike);
    }
    await dbContext.SaveChangesAsync();
    // Daten neu laden
    await LoadTweets();
}
```