# Stil #

(noch zu erledigen)

# Grafiken #

Die grafischen Ebenen lauten in aufsteigender Reihenfolge:

* Hintergrund
* Mitte - Hinten
* Figuren und zugehörige Animationen
* Mitte - Vorne
* Vordergrund
* UI

## Dunkelheit ##

Die einfachste Lösung besteht darin, das Material zu verdunkelnder Sprites auf Sprites-Diffuse zu setzen. Durch eine Lichtquelle können die entsprechenden Sprites dann erhellt werden.

## Grundkonzept ##

Zunächst werden die Grafiken in einem Grafikprogramm aus einzelnen Komponenten zusammengebaut. Diese werden dann nebeneinander gelegt und als .png exportiert. Im Spiele werden die Objekte dann aus einzelnen GameObjects wieder zusammengebaut, die jeweils einen eigenen SpriteRenderer besitzen. 

# Animationen #

## Einblenden zusätzlicher Objekte ##

Ein Imp kann verschiedene Berufe erhalten. Wird ihm ein solcher zugewiesen, werden die entsprechenden gameObjects eingeblendet, indem die daraufliegenden SpriteRenderer auf enabled gesetzt werden.

## Animationen auf verschiedenen Komponenten eines zusammengesetzten GameObjects ##

Der Kobold enthält neben den Animationen für das gesamte Objekt nochmals Animationen für einzelne Bestandteile. Etwa kann der Kopf, die Augen oder auch die Arme bewegt werden. Auf dem GameObject 'Head' eines Kobold liegt deshalb ein eigener AnimatorController. Wichtig bei diesem Vorgehen ist, dass die einzelnen Controller erst zugewiesen werden, wenn alle Animationen vorliegen, da es ansonsten zu Problemen bei der Auswahl von Objekten im Animations-Aufnahmemodus kommt.

## Einbindung der Animationen im Code ##

Die Verweise auf die einzelnen Animationen sind in einer Datei AnimationReferences zusammengefasst. Wird eine Animationen benötigt, so muss der AnimatorController im Skript abgerufen werden und der Methode animator.Play() wird der Verweis auf die Animation übergeben. Wartevorgänge werden mittels StartCoroutine() und WaitForSeconds-Objekten aufeinander abgestimmt.