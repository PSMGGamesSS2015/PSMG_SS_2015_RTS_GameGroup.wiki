# Spielprinzip

## Kernmechanik

Eine Gruppe Imps muss von Punkt A nach Punkt B gelangen und dabei eine Reihe von Hindernissen überwinden. Die Imps bewegen sich solange nach vorne bis sie gegen ein Hindernis laufen und dabei die Laufrichtung ändern.

## Spielobjekte

Das Spiel ist in einzelne 2D-Levels unterteilt. Als Perspektive wird die Seitenansicht gewählt, wie sie bei Jump’n’Run-Spielen üblich ist. 
Die Levels bestehen aus **Start- und Zielpunkt** und einer Strecke zwischen diesen beiden Punkten. Auf dieser Strecke befinden sich Hindernisse in Form von Gegnern und der Umgebung. Beispiele für **Umgebungshindernisse** sind etwa Mauern, Büsche, Felsen, Abgründe oder Anstiege. Unterschieden wird hierbei zwischen gefährlichen und harmlosen Hindernissen. Während erste die eigenen Einheiten verletzen können, laufen diese bei letzteren lediglich in eine andere Richtung. **Gegnerische Einheiten** sind Helden (Ritter, König) oder Monster (Troll, Drache). Passiert der Spieler im Level verteilte **Checkpoints**, so spawnen weitere Imps zukünftig an diesen Punkten und nicht mehr am Levelanfang.

Der Spieler muss den Imps die passenden Berufe zuweisen, damit diese die Hindernisse überwinden können. Zum Beispiel hilft ein Leiterträger dabei, Anstiege zu erklimmen oder ein Bombenleger sprengt Mauern aus dem Weg. Die Berufe lassen sich nochmals grob unterteilen: einige manipulieren die Umgebung, andere bekämpfen bzw. schützen vor gegnerischen Einheiten.

**Zentrale Ressource** des Spielers ist dabei die Anzahl der zu vergebenen Berufe.

## Regelwerk

Die Imps spawnen am Anfang des Levels und gehen vorwärts bis ein Hindernis die Vorwärtsbewegung behindert. Dann ändert der Imp seine Laufrichtung oder interagiert mit dem Objekt
Wählt der Spieler per Mausklick oder Tab-Taste einen Kobold aus, so wird dieser durch einen Kreis um die Beine markiert und es kann ihm ein Beruf zugeteilt werden.
Es besteht eine Obergrenze an zu vergebenden Instanzen pro Beruf: Beispielsweise könnten in einem Level gleichzeitig nicht mehr als vier Schildträger und nicht mehr als ein Sprengmeister erlaubt sein.

## Gewinnbedingungen

Ein Level wird dadurch gewonnen, dass eine Einheit einen Zielort in einem Level erreicht.

## Controls

Die hauptsächliche Interaktionsmöglichkeit des Spielers ist das Verteilen der Berufe der Imps, welches über die Tastatur oder alternativ durch UI-Buttons kontrolliert wird.

# Zielgruppenanalyse

Es soll ein Gelegenheitsspiel (casual game) entwickelt werden, in dem einzelne Abschnitte in der Regel einige Minuten dauern. Dabei sollen alle Altersgruppen und beide Geschlechter angesprochen werden.

## Plattform

Das Spiel wird ausschließlich für Windows-Desktop entwickelt.

## Systemanforderungen

Für die Bedienung werden Tastatur und Maus benötigt. Weitere externe Sensoren sind nicht notwendig. Die Hardwareanforderungen sind minimal und das Spiel läuft auf allen gängigen Rechnern.