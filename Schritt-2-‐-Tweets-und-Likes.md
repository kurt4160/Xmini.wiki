Anlegen der notwendigen Klassen bzw. Erweiterung der bestehenden Klassen und Migration in die Datenbank.
Optional Erweiterung der ApplicationDbContext Klasse für eine Fluent-API-Konfiguration
### ApplicationUser
Verwenden der Klasse ApplicationUser die von IdentityUser ableitet. In dieser werden die zusätzlichen Properties des Users definiert.
Erweiterung um die Properties: Location, ProfilePicture, ProfilePictureContentType, BackgroundPicture, BackgroundPictureContentType

todo ContentType der Bilder
```
Add-Migration AddUserProperties
Update-Database
```
### Tweet
Neue Klasse die die Tweets der User speichert: Id, Text, ApplicationUserId, CreatedAt
Anlegen der Navigationproperties in Tweet und ApplicationUser
```
public ICollection<Tweet>? Tweets { get; set; }
...
public ApplicationUser? ApplicationUser { get; set; }
```
Erweiterung in ApplicationDbContext zur Definition der 1:n Beziehung
```
builder.Entity<Tweet>()
    .HasOne(t => t.ApplicationUser)
    .WithMany(u => u.Tweets)
    .HasForeignKey(t => t.ApplicationUserId);
```
Anlegen des DbSet für Tweets
```
public DbSet<Tweet> Tweets { get; set; } = default!;
```
```
Add-Migration AddTweets
Update-Database
```
### Like
Neue Klasse die die Likes der User speichert. Hat Foreign Keys zu Tweets und ApplicationUser: Id, ApplicationUserId, TweetId
Anlegen der Navigationproperties in Like, Tweet und ApplicationUser
```
public Tweet? Tweet { get; set; }
...
public ICollection<Like>? Likes { get; set; }
...
public ICollection<Like>? Likes { get; set; }
```
Erweiterung in ApplicationDbContext zur Definition der 1:n Beziehungen
```
builder.Entity<Like>()
    .HasOne(l => l.ApplicationUser)
    .WithMany(u => u.Likes)
    .HasForeignKey(l => l.ApplicationUserId);
builder.Entity<Like>()
    .HasOne(l => l.Tweet)
    .WithMany(t => t.Likes)
    .HasForeignKey(l => l.TweetId);
```
Anlegen des DbSet für Likes
```
public DbSet<Like> Likes { get; set; } = default!;
```
```
Add-Migration AddLikes
Update-Database
```