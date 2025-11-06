User sollen ein Hintergrundbild und ein Profilbild hochladen können. 

Das Hintegrundbild soll in der Breite angepasst und in der Höhe abgeschnitten werden damit es 400 Pixel hoch ist.

Das Profilbild ist auf 135x135 Pixel zu verkleinern. Das Layout soll in etwa dem von X entsprechen. 

Hier ein Beispiel:
![Userheader](https://github.com/kurt4160/Xmini/blob/master/userheader.png)
### Hochladen der Bilder
Wenn auf der UserInfo Page der aktuelle User angezeigt wird sollen 2 Buttons den Upload von Hintegrund- und Profilbild ermöglichen. Der Upload funktioniert analog zum Upload eines Bildes zu einem [Tweet](https://github.com/kurt4160/Xmini/wiki/Schritt-7-%E2%80%90-Bilder-in-Tweets#button-zum-hochladen-des-bildes)

#### Beschneiden der Bilder
Zum beschneiden der Bilder wird eine eigene Klasse ImageProcessing angelegt. Die einfachste Möglichkeit ist das Nuget Package System.Drawing.Common zu verwenden. Das hat den Nachteil, dass es nur unter Windows funktioniert. Es soll hier aber der einfachheit halber verwendet werden.
```
namespace Xmini.Tools
{
    using System;
    using System.Drawing;
    using System.Drawing.Imaging;
    using System.IO;

    /// <summary>
    /// Hilfsklasse für einfache Bildoperationen mit System.Drawing.
    /// Diese Klasse ist bewusst einfach gehalten, damit Anfänger\*innen sie verstehen können.
    /// </summary>
    /// <remarks>
    /// Achtung: System.Drawing (System.Drawing.Common) ist auf Windows am stabilsten. Auf Linux/macOS
    /// ist zusätzliche native Bibliothek (libgdiplus) erforderlich und Microsoft empfiehlt
    /// für plattformübergreifende Server-Anwendungen Bibliotheken wie SixLabors.ImageSharp.
    /// </remarks>
    public class ImageProcessing
    {
        /// <summary>
        /// Schneidet die obere Region eines Bildes aus und gibt sie als neues Bild-Bytearray zurück.
        /// Die Breite bleibt erhalten, die Höhe wird auf <paramref name="cropHeight"/> begrenzt.
        /// Wenn das Quellbild kürzer ist als <paramref name="cropHeight"/>, wird die tatsächliche
        /// Bildhöhe verwendet (es erfolgt kein Upscaling).
        /// </summary>
        /// <param name="imageBytes">Die Bilddaten als Byte-Array (z. B. aus DB oder Upload).</param>
        /// <param name="contentType">
        /// Der MIME-Typ des Bildes (z. B. "image/png", "image/jpeg").
        /// Dieser Wert wird verwendet, um das Ausgabedateiformat zu wählen. Kann null/leer sein;
        /// dann wird JPEG als Fallback verwendet.
        /// </param>
        /// <param name="cropHeight">Gewünschte Höhe des ausgeschnittenen Bereichs in Pixel (Standard 400).</param>
        /// <returns>Byte-Array des zugeschnittenen Bildes im gewählten Ausgabeformat.</returns>
        /// <exception cref="ArgumentNullException">Wenn <paramref name="imageBytes"/> null ist.</exception>
        /// <exception cref="ArgumentException">Wenn <paramref name="imageBytes"/> leer ist oder <paramref name="cropHeight"/> &lt;= 0.</exception>
        public static byte[] CropTop(byte[] imageBytes, string contentType, int cropHeight = 400)
        {
            if (imageBytes is null)
                throw new ArgumentNullException(nameof(imageBytes));
            if (imageBytes.Length == 0)
                throw new ArgumentException("imageBytes darf nicht leer sein.", nameof(imageBytes));
            if (cropHeight <= 0)
                throw new ArgumentException("cropHeight muss größer als 0 sein.", nameof(cropHeight));

            // Lade Bild aus dem übergebenen Byte-Array
            using var inMs = new MemoryStream(imageBytes);
            using var bmp = new Bitmap(inMs);

            // Breite bleibt gleich, Höhe ist das Minimum aus gewünschter Höhe und Originalhöhe
            int width = bmp.Width;
            int height = Math.Min(cropHeight, bmp.Height);

            // Definiere das Rechteck oben links mit voller Breite und berechneter Höhe
            var cropRect = new Rectangle(0, 0, width, height);

            // Clone erzeugt eine neue Bitmap mit dem zugeschnittenen Bereich
            using var cropped = bmp.Clone(cropRect, bmp.PixelFormat);

            // Schreibe die zugeschnittene Bitmap in einen MemoryStream im gewählten Format
            using var outMs = new MemoryStream();
            var format = GetImageFormat(contentType) ?? ImageFormat.Jpeg;
            cropped.Save(outMs, format);

            // Rückgabe der Bytes des neuen Bildes
            return outMs.ToArray();
        }

        /// <summary>
        /// Hilfsmethode, die aus einem Content-Type einen passenden ImageFormat-Wert bestimmt.
        /// Gibt null zurück, wenn kein direkter Treffer vorhanden ist (FALLBACK zu JPEG möglich).
        /// </summary>
        /// <param name="contentType">MIME-Typ, z. B. "image/png".</param>
        /// <returns>Entsprechendes <see cref="ImageFormat"/> oder null, wenn unbekannt.</returns>
        private static ImageFormat GetImageFormat(string contentType)
        {
            if (string.IsNullOrEmpty(contentType)) return null;
            contentType = contentType.ToLowerInvariant();

            // WebP wird hier zu JPEG gemappt, weil System.Drawing kein WebP-Encoder hat.
            return contentType switch
            {
                "image/png" => ImageFormat.Png,
                "image/gif" => ImageFormat.Gif,
                "image/bmp" => ImageFormat.Bmp,
                "image/webp" => ImageFormat.Jpeg, // Fallback, kein native WebP-Support in System.Drawing
                "image/jpeg" or "image/jpg" => ImageFormat.Jpeg,
                _ => ImageFormat.Jpeg
            };
        }
    }
}
```
Bevor das hochgeladene Bild in der Datenbank gespeichert wird, wird es auf die passende Größe skaliert und beschnitten.
```
// Browser-seitiges Skalieren: RequestImageFileAsync skaliert auf das angegebene Begrenzungsrechteck.
var resized = await file.RequestImageFileAsync(file.ContentType, 1024, 768);

using var ms = new MemoryStream();
await resized.OpenReadStream(_maxFileSize).CopyToAsync(ms);
// Bild zuschneiden (unten abschneiden)
User.BackgroundPicture = ImageProcessing.CropTop(ms.ToArray(), resized.ContentType);
```
#### Speichern der Bilder
Der User wurde im OnInitializedAsync() geladen. Der DbContext dazu existiert später nicht mehr. Das User Objekt ist nicht mehr mit dem DbContext des EF verbunden. Das modifizierte User Objekt muss einem DbContext erst wieder hinzugefügt werden.
```
ApplicationDbContext dbContext = await Factory.CreateDbContextAsync();
dbContext.Attach(User);
dbContext.Entry(User).State = EntityState.Modified;
await dbContext.SaveChangesAsync();
```
### Darstellung der Bilder
#### CSS Spielerei
Für die Darstellung wird CSS verwendet. Der Header der UserInfo Page wird um die zwei Images erweitert
```
@if (User.BackgroundPicture != null)
{
    <div class="user-header">
        <img src="@BackgroundImageSource" alt="Headerbild" class="header-img" />
        <div class="avatar-wrap">
            <img src="@ProfileImageSource" alt="Avatar" class="avatar-img" />
        </div>
    </div>
}
<div class="fw-bold mt-6">@User.UserName</div>
```
Um Styles für eine Page zu verwenden wird ein neues File im gleichen Verzeichnis wie die Page angelegt. Das File heißt genau so wie die Page und hat als Extension .css. In dem Fall also  UserInfo.razor.css

Im Visual Studio wird das File unter der Page angezeigt.

Der Vorteil dieser Methode ist, dass es zu keinen Namenskonflikten kommen kann wenn in verschiedenen Pages Styles mit gleichem Namen verwendet werden. Im Debugger ist nach Änderungen im CSS immer die Page mit STRG+F5 neu zuladen.

Die Styles hat chatGPT angelegt
```
/* Container für den Header (Positioning-Context) */
.user-header {
    position: relative;
    /* optional: max-breite für zentriertes Layout */
    width: 100%;
}

/* Breites Header-Bild:
   - aspect-ratio sorgt für Höhe / Proportion
   - object-fit: cover schneidet das Bild zur besseren Ansicht */
:global(.header-img), .header-img {
    width: 100%;
    aspect-ratio: 21 / 9; /* Beispiel: sehr breiter Header */
    object-fit: cover;
    object-position: center;
    display: block;
}

/* Avatar-Größe als CSS-Variable, responsiv mit clamp()
   clamp(Min, Preferred, Max) -> Min 56px, bevorzugt 12vw, Max 140px */
:root {
    --avatar-size: clamp(56px, 12vw, 140px);
}

/* Wrapper, der das Avatar absolut positioniert */
.avatar-wrap {
    position: absolute;
    left: 1.25rem; /* Abstand vom linken Rand (anpassbar) */
    bottom: 0;
    width: var(--avatar-size);
    height: var(--avatar-size);
    z-index: 5; /* über dem Header-Bild */
    pointer-events: none; /* optional: macht Avatar nicht klickbar, entferne wenn Klick gewünscht */
    transform: translateY(50%); /* Korrigiert Position in manchen Kombinationen */
}

/* Rundes Avatar-Bild */
.avatar-img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
    display: block;
    border: 4px solid #fff; /* weiße Umrandung wie im Beispiel */
    box-shadow: 0 6px 18px rgba(0,0,0,0.25);
    background-color: #fff; /* fallback falls Bild transparent/ lädt */
    pointer-events: auto; /* falls Avatar doch klickbar sein soll */
}

/* Kleiner Bildschirm: weniger Abstand links (optional) */
@media (max-width: 480px) {
    .avatar-wrap {
        left: 0.75rem;
        --avatar-size: clamp(48px, 18vw, 96px);
    }
}
```
#### Neue REST Services für Bilder
Um die Bilder zu laden werden analog zu den Tweet Bilder zwei zusätzliche REST Services angelegt
```
app.MapGet("/images/background/{userid}", async (string userid, IDbContextFactory<ApplicationDbContext> factory) =>
{
    ApplicationDbContext dbContext = await factory.CreateDbContextAsync();
    var user = await dbContext.Users.FindAsync(userid);
    if (user == null || user.BackgroundPicture == null || user.BackgroundPictureContentType == null)
    {
        return Results.NotFound();
    }
    return Results.File(user.BackgroundPicture, user.BackgroundPictureContentType);
});
```
```
app.MapGet("/images/profile/{userid}", async (string userid, IDbContextFactory<ApplicationDbContext> factory) =>
{
    ApplicationDbContext dbContext = await factory.CreateDbContextAsync();
    var user = await dbContext.Users.FindAsync(userid);
    if (user == null || user.ProfilePicture == null || user.ProfilePictureContentType == null)
    {
        return Results.NotFound();
    }
    return Results.File(user.ProfilePicture, user.ProfilePictureContentType);
});
```
### Aktualisieren der Bilder
Da sich die Url der Bilder nicht ändert wenn diese aktualisiert werden, wird an die Url noch eine "Versionsnummer" angehängt. Diese ist der aktuelle Timestamp. Wenn sich das Bild geändert hat wird die Url mit einem neuen Timestamp aktualisiert und das neue Bild wird geladen.
```
<img src="@BackgroundImageSource" alt="Headerbild" class="header-img" />
```
```
private string BackgroundImageSource => $"/images/background/{User?.Id}?v={_backgroundImageVersion}";
```
```
private string _profileImageVersion = DateTime.UtcNow.Ticks.ToString();
```
```
await dbContext.SaveChangesAsync();
// Versions-String aktualisieren, damit das neue Bild angezeigt wird
_backgroundImageVersion = DateTime.UtcNow.Ticks.ToString();
StateHasChanged();
```