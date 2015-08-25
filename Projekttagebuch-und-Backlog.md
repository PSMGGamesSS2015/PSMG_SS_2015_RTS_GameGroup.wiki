# Projekttagebuch

## Aufgabenverteilung

_Imperator_ stellte im Kurs die kleinste Entwicklergruppe mit lediglich drei Mitgliedern. Die Aufgabenverteilung brachte einige Herausforderungen mit sich und eine ausgeglichene Auslastung war schwierig zu erreichen. Alle Gruppenmitglieder waren jedoch stets mit viel Engagement bei der Sache und die folgende Übersicht kann nur einen groben Eindruck vermitteln. Dass manche Gruppenmitglieder an mehr Aufgabenbereichen beteiligt waren als andere lässt nicht auf mangelnde Absprache schließen, sondern ist dem enormen Umfangs des Projektes geschuldet.

* **Brem, David**: Projektleitung, Präsentation und Dokumentation, Repository-Verwaltung, Programmierung, Asseterstellung, Figuren-Modellierung in Unity, Szenen-Modellierung in Unity, Animationen, Text-Design, Level-Design, Benutzeroberfläche

* **Tobias Goeltz**: Repository-Verwaltung, Programmierung, Asseterstellung, Figuren-Modellierung in Unity, Szenen-Modellierung in Unity, Benutzeroberfläche

* **Jan Guegel**: Präsentation und Dokumentation, Repository-Verwaltung, Animationen, Kommunikation mit dem Audiokurs, Text-Design, Level-Design, Nutzertests

## Tasks und Priorisierung

Unser Hauptaugenmerk lag auf der Gestaltung einer stimmungsvollen Erzählwelt, die gut mit den Spielmechaniken ineinandergreift. Dementsprechend entfiel die meiste Arbeit auf die Entwicklung von Figuren und Umgebungen. Vor allem in Design und Umsetzung der Rätsel in den einzelnen Spielabschnitten wurde viel Zeit investiert. Dies umfasst die Asseterstellung, die Modellierung und Animation von Szenen und Objekten in Unity sowie die Implementierung entsprechender Mechaniken im Code. 

Wegen des damit verbundenen Aufwands wurde bei der Benutzeroberfläche auf ein schlankes Konzept zurückgegriffen, das lediglich aus Haupt- und Pausenmenü sowie aus einer InGame-Bedienleiste besteht. Hierzu kommen jedoch noch zahlreiche Hinweismeldungen für den Nutzer, die teils in die Oberfläche, teils in die Spielwelt selbst eingebaut worden sind. Die Gestaltung der Benutzeroberfläche stellt deshalb insgesamt auch einen sehr umfangreichen Themenblock dar.

Wegen der kleinen Entwicklergruppe von nur drei Personen haben wir uns gegen persistente Datenspeicherung und ein Einstellungsmenü entschieden. Auch unterschiedliche Spielmodi wurden nicht umgesetzt und bei der Erstellung von Spielabschnitten haben wir auf Qualität statt auf Quantität gesetzt - waren zu Projektbeginn (utopische) 10-15 Abschnitte geplant, so sind letztlich vier herausgekommen.

## Projektverlauf und Meilensteinbericht

Für die ersten beiden Reviews waren Meilensteine auf _GitHub_ angelegt und mit entsprechenden Issues befüllt worden. Jedoch sind bei der Konkretisierung vieler Issues Probleme aufgetreten und wegen der fehlenden Erfahrung mit Unity war der Zeitaufwand für manche Aufgaben nicht abschätzbar. Deshalb haben wir im weiteren Projektablauf ein anderes System verwendet und Meilensteile für bestimmte Themenbereiche wie etwa „Spielereinheiten“ oder „Spielwelt: Umgebung“ angelegt. Dadurch ließ sich gut nachverfolgen, auf welche Themenbereiche die meiste Arbeit entfällt. Ziele für die einzelnen Reviews haben wir uns natürlich trotzdem gesteckt und diese meist auch größtenteils erreicht. Der Projektstand zum Zeitpunkt der einzelnen Reviews ist im Folgenden kurz aufgelistet.

* **Review 01 (am 24. April 2015)**: Um das Spielprinzip testen zu können, wurde ein Prototyp mit Balsamiq erstellt. Darin waren Strichmännchen und Grafiken eines Schwerts, eines Schilds, einer Bombe und einer Leiter enthalten. Die Grafiken wurden vom Entwickler bewegt und die Tester konnten Anweisungen geben, was sie als nächstes tun würden.
* **Review 02 (am 22. Mai 2015)**: Ein Testlevel war fertig ausgearbeitet und spielbar, jedoch fehlten die Animationen von Figuren und deren Interaktionen.
* **Review 03 (am 12. Juni 2015)**: Ein Testlevel war komplett spielbar und mit Grafiken und Animationen ausgestattet. Konzepte für Bedienung und User-Interface, Gegnertypen, drei Level sowie ein Umgebungsstilset waren fertig ausgearbeitet.
* **Review 04  (am 03. Juli 2015)**: Ein umfangreicher war komplett spielbar und mit Grafiken und Animationen ausgestattet. Das umfasst Grafiken und Animationen für fünf Berufe eines Kobolds, Umgebungsgrafiken und Sounds. Zusätzlich waren Grafiken und Animationen für einen Drachen erstellt worden.
* **Review 05 (am 17. August 2015)**: Ein umfangreicher war komplett spielbar und mit Grafiken und Animationen ausgestattet. Grafiken und Animationen für einen Troll, einen Drachen, einen König und eine Prinzessin waren fertig. Es lagen Stilsets für drei Umgebungen vor. Die meisten Sounds waren eingebunden. Zusätzlich war ein Hauptmenü angelegt worden. Für drei weitere Szenen war die Modellierung in Unity begonnen worden.

## Aufgetretene Probleme

Einige Schwierigkeiten wurden bereits an anderer Stelle geschildert, so etwa die schwierige Aufgabenverteilung. Sie werden deshalb in dieser Liste nicht nochmals aufgeführt.

* **Gewählte 2D-Perspektive**: Wir haben uns für eine leicht von rechts oben angeschnittene Seitenansicht entschieden. Aus dieser ließ sich unserer Ansicht nach gestalterisch mehr herausholen, als aus einer reinen 2D-Seitenansicht. Jedoch haben wir den Aufwand unterschätzt, der dadurch letztlich entstanden ist, denn bei jeder Grafik und jeder Animation musste das Design einen leichten 3D-Eindruck vermitteln, obwohl wir mit 2D-Assets arbeiteten. Gerade bei Plattformen stellte sich dies als äußerst kompliziert heraus und verursachte großen Aufwand. Letzten Endes hat dadurch das Projekt eine ganz andere Richtung genommen, als wir zunächst im Sinn hatten: So stand stets die stimmungsvolle Welt und weniger das Erstellen von vielen Levels im Vordergrund.
* **Kompositions-Ansatz**: Wir haben einen Entwicklungsansatz gewählt, der Figuren dadurch animiert, dass alle Komponenten als einzelne GameObjects modelliert werden. Dies erlaubt viele Freiräume, wird jedoch schnell kompliziert. Ein Kobold in Unity besteht aus mehr als 50 Objekten. Allein diese in die richtige Z-Ordnung zu bringen, verlangt viel Zeit. 
* **Einarbeitung in Unity und C#**: Gerade zu Beginn der Entwicklung hatten die einzelnen Teammitglieder unterschiedlich viel Zeit, sich mit der Unity-Entwicklungsumgebung und der Programmiersprache C# auseinanderzusetzen. Das erschwerte die Zusammenarbeit enorm. Auch mussten viele Dinge ausprobiert und dann doch wieder verworfen werden, um zu soliden Lösungen zu finden. Die Scrum-Methodik sauber anzuwenden war dabei kaum möglich, da der produzierte Code und die Unity-Lösungen vielfach überarbeitet werden mussten.

# Backlog

## Umgesetzte Vorhaben

* **Sechs Berufe eines Kobolds**: Einem Kobold können sechs verschiedene Berufe zugewiesen werden, die unterschiedlich aufeinander und auf die Umgebung reagieren: _Piekser_ (=Speerträger), _Feigling_ (=Schildträger), _Leiterträger_, _Sprengmeister_ (=Bombenleger), _Feuerteufel_ (=Fackelträger) und _Schwarzenegger_ (=Träger einer geschmackvollen schwarzen Sonnenbrille).
* **Vier Levels**: In vier umfangreichen Levels muss der Spieler seine Koboldhorde durch Geschicklichkeit und Knobeln zum Ziel führen. Ob im idyllischen Dorf _Koboldingen_, in den _Kirschenspitzbergen_ oder dem düsteren Verlies von _Schloss Tortenguss_ – jeder Level hat einen individuellen Anstrich und verlangt teils vertraute, teils neue Herangehensweisen vom Spieler.
* **Individueller Indie-Stil**: Bis auf einige Partikelsysteme des Unity Standard Asset Package sind alle Grafiken und Unity-Prefabs selbst erstellt. Über 150 Spritesheets wurden mit _Inkscape_, _Gimp_ und _Blender3D_ angefertigt. Dazu kommen über 70 Animationen. Als Richtschnur diente dabei stets das Motiv „König entführt die Kobold-Prinzessin, weil sie eine so gute Bäckerin ist“. Das Ergebnis ist eine quietschbunte Comic-Optik, die durch ihren rustikalen Charme der Marke Eigenbau besticht. 
* **Voll vertonte Geschichte**: Ein Kobold-Erzähler leitet den Spieler durch die Spielwelt. Dabei sind alle Texte voll vertont. Auch die Spielfiguren melden sich bei Interaktionen zu Wort.
* **Soundtrack und Umgebungsgeräusche**: Über 10 verschiedene Musikstücke schaffen eine atmosphärische Kulisse für die Rätsel- und Geschicklichkeitseinlagen von _Imperator_. Mehr als 120 Umgebungsgeräusche erwecken die Spielwelt auch akustisch zum Leben.
* **Hauptmenü, InGame-Menü, Pausenmenü**: Aufwendig gestaltete Menüs führen den Spieler durch das Spiel und sorgen dafür, dass er stets Übersicht und Kontrolle behält.
* **König Krümelbart, Ritter, Troll, Drache, Prinzessin Koboldigunde**: _Imperator_ bevölkert seine Spielwelt mit Charakteren, die im Gedächtnis bleiben. Die einzelnen Gegnertypen verlangen dabei unterschiedliche Herangehensweisen und können meist auf mehrerlei Art mit den spielergesteuerten Kobolden interagieren. 

## Nicht umgesetzte Vorhaben

* **Kampf gegen König Krümelbart**: Krümelbart ist der Bösewicht in Imperator. Deshalb war eine eigene Szene geplant, in der der Kampf gegen den König inszeniert werden sollte. Geplant war, dass dabei alle Berufe zum Einsatz kommen: Der König kann mit seinem Schwert angreifen und Mehlsäcke werfen: Ziel ist es, Kobolde so als Ziele für die Säcke positionieren, dass die Säcke in einen Ofen fallen. Dieser backt dann daraus einen Kuchen, den der Schwarzenegger-Kobold dem König zuwirft. Während er diesen verzehrt, ist er durch den Speerträger angreifbar.
* **Mehr Level im Stilset von Koboldingen, dem Rotgebirge und Schloss Tortenguss**
* **Stilset Zimtwald**: Es war eigenes Stilset für einen Wald war geplant. Mögliche Interaktionselemente wären etwa Blätter und Äste, die als Sprungfedern dienen, oder sich biegen, wenn Gewicht darauf platziert wird. 
* **Persistente Datenspeicherung**: In der Abgabeversion kann Imperator keine Daten dauerhaft Speichern. Der Wechsel zwischen einzelnen Level geschieht im Spielverlauf oder über die verschiedenen Menüs.
* **Einstellungs-Menü**: Ein Einstellungsmenü für Parameter wie etwa die Lautstärke einzelner Audiospuren oder das Einstellen des Schwierigkeitsgrads war anfänglich geplant, wurde jedoch aus Zeitgründen nicht umgesetzt. 
* **Verschiedene Siegbedingungen**: Ursprünglich waren verschiedene Siegbedingungen geplant, etwa „Beschütze die Prinzessin“ oder „Verliere nicht mehr als drei Kobolde“.
* **Weitere Berufe für Kobolde**: Weitere Berufe für einen Kobold waren zunächst angedacht, beispielsweise ein _Pfuscher_ (=Handwerker), der Schraubenschlüssel und Magnet mit sich trägt, und ein _Plagegeist_ mit einer Steinschleuder.