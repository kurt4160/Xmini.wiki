User sollen ein Hintergrundbild und ein Profilbild hochladen können. 

Das Hintegrundbild soll in der Breite angepasst und in der Höhe abgeschnitten werden damit es 400 Pixel hoch ist.

Das Profilbild ist auf 135x135 Pixel zu verkleinern. Das Layout soll in etwa dem von X entsprechen. 

Hier ein Beispiel:
![Userheader](https://github.com/kurt4160/Xmini/blob/master/userheader.png)
### Hochladen der Bilder
Wenn auf der UserInfo Page der aktuelle User angezeigt wird sollen 2 Buttons den Upload von Hintegrund- und Profilbild ermöglichen. Der Upload funktioniert analog zum Upload eines Bildes zu einem [Tweet](https://github.com/kurt4160/Xmini/wiki/Schritt-7-%E2%80%90-Bilder-in-Tweets#button-zum-hochladen-des-bildes)

####Beschneiden der Bilder
Zum beschneiden der Bilder wird eine eigene Klasse ImageProcessing angelegt. Die einfachste Möglichkeit ist das Nuget Package System.Drawing.Common zu verwenden. Das hat den Nachteil, dass es nur unter Windows funktioniert. Es soll hier aber der einfachheit halber verwendet werden.

