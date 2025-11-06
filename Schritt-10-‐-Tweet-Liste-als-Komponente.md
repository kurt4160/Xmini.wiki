Die Liste der Tweets wird derzeit an zwei Stellen praktisch identisch verwendet. Der Code und das Layout wurden dupliziert.

Es bietet sich deshalb an die Liste der Tweets in eine eigene wiederverwendbare Komponente auszulagern.

Razor Komponenten werden am besten in den Ordner gelegt in dem auch die Pages liegen oder in einen Unterordner davon.

Razor Komponenten sind analog den Pages aufgebaut, haben allerings keine @page definiert.

#### Umbau von Home.razor
Für die Liste der Tweets wird ein TweetListComponent.razor File im Unterordner von Pages angelegt (z.B. Components).

* Das Layout der Tweetlisten und dessen Programmcode aus Home.razor kopieren
* Das Layout der Tweetlisten und dessen Programmcode aus Home.razor löschen

In Home.razor wird auf die neue Komponente verwiesen
```
...
</EditForm>
<hr/>

<TweetListComponent />

@code {
...
```
Damit die Komponente gefunden wird ist ein entsprechendes using anzugeben
```
@using Xmini.Components.Pages.Components
```
#### Umbau von UserInfo.razor