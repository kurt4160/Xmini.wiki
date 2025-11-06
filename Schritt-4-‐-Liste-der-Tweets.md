Auf der Home Page soll eine Liste der aktuellsten 10 Tweets angezeigt werden.
Variable für die Tweets
```
private List<Tweet>? _modelLastTweets;
```
Eine Methode um die letzten 10 Tweets zu laden
```
private async Task LoadTweetsAsync()
{
    ApplicationDbContext dbContext = await Factory.CreateDbContextAsync();
    // Letzte 10 Tweets laden, sortiert nach Erstellungsdatum absteigend
    // Inkludiere die zugehörigen Benutzer und die Likes
    _modelLastTweets = await dbContext.Tweets
        .OrderByDescending(t => t.CreatedAt)
        .Include(u => u.ApplicationUser)
        .Include(l => l.Likes)
        .Take(10)
        .ToListAsync();
    // UI aktualisieren
    StateHasChanged();
}
```
Die Tweets sollen beim Initialiseren der Page und nach dem Speichern geladen werden
```
protected override async Task OnInitializedAsync()
{
    await LoadTweetsAsync();
    await base.OnInitializedAsync();
}
```
Die Liste der Tweets wird mit Razor Syntax erstellt
```
@if (_modelLastTweets != null && _modelLastTweets.Count > 0)
{
  foreach (var tweet in _modelLastTweets)
  {
      @* mb-3: margin-bottom 3 *@
      <div class="mb-3">
          @* fw-bold: font-weight bold *@
          <div class="fw-bold">
              @* Username und Create Time *@
              @((tweet.ApplicationUser?.UserName) ?? tweet.ApplicationUserId ?? "Unknown")
              (@tweet.CreatedAt.ToLocalTime())
          </div>
          @* white-space: pre-wrap; sorgt dafür, dass Zeilenumbrüche im Text erhalten bleiben *@
          <div style="white-space: pre-wrap;">
              @((tweet.Text) ?? string.Empty)
          </div>
      </div>
      <hr />
  }
```