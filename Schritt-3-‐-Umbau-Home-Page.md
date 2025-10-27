### Aufruf nur mit Authorisierung
Wird über ein Attribut gesteuert
```
@attribute [Authorize]
```
### Formular mit Eingabefeld für Tweet und einem Post Button
Hier wird twoway DataBinding verwendet
```
<EditForm Model="_model" OnValidSubmit="HandleValidSubmit">
    <DataAnnotationsValidator />
    <div class="mb-3">
        <InputTextArea id="text" class="form-control" rows="3" @bind-Value="_model.Text" placeholder="Was gibt's Neues?" />
        <ValidationMessage For="@(() => _model.Text)" />
    </div>
    <button type="submit" class="btn btn-primary">Posten</button>
</EditForm>
```
Das Model ist hier ein Tweet Objekt
```
private Tweet _modelTweet = new();
```
### Validierung der Eingaben
Die Kriterien für die Valdidierung werden über Attribute bei den Properties gesteuert
```
[Required(ErrorMessage = "Der Text des Tweets ist erforderlich.")]
[MaxLength(280, ErrorMessage = "Der Text des Tweets darf maximal 280 Zeichen lang sein.")]
public string? Text { get; set; }
```
### Speichern
Nach der Ermittlung der Id des angemeldeten Users wird der Tweet in der Datenbank gespeichert
```
ApplicationDbContext dbContext = await Factory.CreateDbContextAsync();
// Sicherstellen, dass der Benutzer authentifiziert ist
if (_userId != null)
{
    // Tweet dem Benutzer zuordnen und speichern
    _modelTweet.ApplicationUserId = _userId;
    dbContext.Tweets.Add(_modelTweet);
    await dbContext.SaveChangesAsync();
    // Daten neu laden
    await LoadTweets();
    // Neuen Tweet bereitstellen
    _modelTweet = new Tweet();
}
```