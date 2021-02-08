Welcome to the CinemaPrimeAPI wiki!

# Das Projekt
Im Rahmen der Vorlesung Wirtschaftsinformatik II wird Cinema Prime als ein Kinoticketreservierungsprogramm aufgesetzt.
Es soll möglich sein, eine Filmvorstellung in einem (imaginären) Kino zu reservieren, wobei vor allem die Sitzplatzauswahl und der Buchungsprozess selbst nicht fehlen dürfen. 
Wenn dieses Programm fertig ist, ist unser Ziel, dass man aus aktuell im Kino laufenden Filmen auswählen, Trailer zu diesen Filmen anschauen und einen Sitzplatz zur gewünschten Zeit auswählen kann.
Zusätzlich soll die Möglichkeit bestehen, uns zu kontaktieren und auf Google maps zu finden.

# Die Entwickler
- Constantin Koch, Hauptentwickler im Backend, der auch an besonders schwierigen Stellen bei dem Frontend mithilft
- Christian Leingang, Hauptentwickler im Frontend
- Florian Krauß, für Dokumentation und Präsentation zuständig, hilft im Front- und Backend
- Tobias Hoffmann, hilft im Front- und Backend, sowie bei der Präsentation

# Das Frontend
Unser Frontend wird mit der JavaScript-Bibliothek React erstellt und ist in Type-/Javascript, CSS und HTML geschrieben.
Der Großteil unserer Webseiten ist bereits fertiggestellt, das beinhaltet die Filmübersicht, bei der, dank der Verbindung zu der entsprechenden Datenbank im Backend, eine dynamische Auswahl aller aktuell im Kino laufenden Filme, sowie einer kurzen Beschreibung angezeigt wird.
Wird einer dieser Filme ausgewählt, wird man auf eine, diesem Film gewidmete, Seite weitergeleitet, auf der eine genauere Zusammenfassung des Films, sowie ein Trailer (momentan nur der YouTube-Link zu dem Trailer) zu finden sind.
Diese Seite bietet außerdem die Schnittstelle zu dem Bezahlvorgang (der momentan noch nicht implementiert wurde), da hier der Zeitpunkt der gewünschten Vorstellung ausgewählt wird, woraufhin man zu der Sitzplatzauswahl weitergeleitet werden soll.
Zusätzlich wurde bereits eine Landingpage eingebaut und eine EMail-Adresse für das Kino erstellt, die die Nachrichten bekommen soll, die auf der Contactpage eingegeben werden können. Es wurden zusätzlich die Reiter Informationen und Registrieren in die Nav Bar eingebaut und die entsprechenden Seiten mit den passenden Funktionen gefüllt, so findet man auf der Informationsseite aktuelle Informationen wie Corona-News und Öffnungszeiten, auf der Kontaktseite findet man eine Karte mit dem Standort des Kinos, sowie die Möglichkeit Nachrichten an Cinema Prime zu schicken, die bis jetzt allerdings noch nicht fertig gestellt wurden.
Auf der Registrieren-Seite kann man bereits alle notwendigen Informationen eingeben und es wird darauf geachtet, dass beide Passwörter gleich sind, allerdings kann noch kein Account erstellt werden.
Mit dem AGB-Generator wurden Beispiel-AGBs für CinemaPrime erstellt und es wurde ein Impressum, ein Newsletter-abbonieren-Button, sowie FAQs erstellt, die auf jeder Seite zur Verfügung stehen.


# Das Backend
Das Backend wird mit Javascript Springboot erstellt und fast ausschließlich in Java geschrieben.
Über mongoDB wurde eine Datenbank angeknüpft, die die aktuell im Kino laufenden Filme enthält, wodurch unser Programm immer aktuell bleibt und automatisch aktualisiert wird, wenn Filme in das Sortiment reingenommen oder entfernt werden.
Der Großteil des Buchungsprozesses ist bereits implementiert, so steht bereits das Kino, der Kinosaal, die Vorstellung und der Sitz, lediglich das Ticket fehlt an dieser Stelle noch. Dementsprechend ist die Logik dafür ein Kino, einen Saal, etc. auszuwählen bereits vorhanden, es fehlt nur noch das Gegenstück im Frontend, sowie die Ticketgenerierung.
Ein Großteil der Klassen, die hier verwendet wurden, wurden auf eine eigene Datenbank ausgelagert, die mit dem Backend verbunden ist.
Die Logik für einen Login und einen Benutzer, sowohl Kunde, als auch Admin, wurde ebenfalls bereits implementiert.
Das Backend wurde zum Großteil bereits mit dem Frontend verbunden, was momentan noch fehlt ist das Buchungssystem im Frontend und die Anbindung an dieses. 
Zusätzlich wurde mit GitHub Pages und Netlify versucht, die Webseite online zugänglich zu machen, was Größtenteils funktioniert, allerdings funktioniert die Anbindung an das Backend noch nicht komplett, weshalb die Filme noch nicht angezeigt werden können.