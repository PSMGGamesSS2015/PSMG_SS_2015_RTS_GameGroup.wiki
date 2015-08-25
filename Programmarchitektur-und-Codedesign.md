# Bausteine #

Grob unterschieden werden können die übergeordneten **Manager-Skripte**, die konzeptionell nicht an einzelne, sichtbare Objekte im späteren Spiel gebunden sind, von den **Controller-Skripten**, die das Verhalten einzelner Objekte definieren.

## Übergeordnete Komponenten (Manager) ##

Imperator setzt in den übergeordneten Komponenten auf eine modulare Struktur: diese umfasst als zentrales Element einen GameManager, der verschiedene Submodule lädt und miteinander kommunizieren lässt. Ein LevelManager, ein ImpMananger, ein InputManager, ein SoundManager und ein UIManager zählen zu diesen Komponenten.

Diese Komponenten kommunizieren untereinander durch Ereignisse. Umgesetzt wird dies durch ein Observer-Pattern: Jeder Manager stellt ein Listener-Interface zur Verfügung, über das sich interessierte Klassen über wichtige Ereignisse informieren lassen können. Die Registrierungen werden im GameManager vorgenommen.

Alle Manager sind im Singleton-Pattern programmiert und sind deshalb von jeder Stelle im Code aus zugänglich.

## Sichtbare Komponenten (Controller) ##

Die Kommunikation zwischen einzelnen Spielobjekten findet direkt über Methodenaufrufe statt. Der Controller stellt das übergeordnete Code-Objekt eines sichtbaren GameObjects dar. Kommunizieren verschiedene Skripts miteinander, die auf unterschiedlichen GameObjects liegen, so funktioniert die Kommunikation über die Controller.

## Service ##

Ein Service ist ein untergeordnetes Skript, das von einem Controller oder Manager erzeugt und an das GameObject gebunden wird, auf dem der Controller oder Manager liegt. Es kapselt eine übersichtliche Menge an zusammengehöriger Funktionalität und umfasst durchschnittlich in etwa zwischen 100 und 300 Zeilen Quellcode.

# Aufbau #

Im Folgenden wird kurz die Logik beschrieben, die aufgerufen wird, wenn das Spiel gestartet wird. Falls jemand Interesse daran hat, das Projekt fortzuführen, so sollte er zunächst diese Reihenfolge nachvollziehen:

* Ein **Loader-Skript** instanziiert eine GameManager-Objekt, das so konfiguriert wird, dass es beim Laden eines Levels nicht zerstört wird.
* Das **GameManager-Skript** erstellt alle weiteren Manager-Skripte und konfiguriert die Kommunikation zwischen ihnen.
* Der **LevelManager** lädt Levels und informiert interessierte Klassen darüber. Beim Laden kann ihm eine **LevelConfig** mitgegeben werden, in der einige Festlegungen enthalten sind, wie etwa die maximale Anzahl an Kobolden oder die Berufe, die zu Levelbeginn vergeben werden können. Er schickt über ein Observer-Interface die geladenen Level an interessierte Klassen. Im **Level**-Objekt sind die wichtigsten Objekte wie etwa Start und Ziel gekapselt, so dass sie im weiteren Code leicht zugänglich sind und nicht umständlich neu gesucht werden müssen.
* Der **ImpManager** erzeugt und verwaltet die Kobolde in den einzelnen Levels.
* Der **InputManager** verwaltet Nutzereingaben.
* der **UIManager** erzeugt und verwaltet in den einzelnen Levels die Benutzeroberfläche.

# Weitere Hinweise #

* **Referenzen**: Um im Code bequem auf Sounds, Animationen, Tags, Ebenen und Szenen zugreifen zu können, wurden Referenzdateien angelegt, die Konstanten für die entsprechenden Dateien enthalten.
* **Figuren**: Um den Code für die Controller der einzelnen Figuren übersichtlich zu halten, wurde auf eine serviceorientierte Architektur zurückgegriffen. Der Controller stellt die Schnittstelle nach außen hin dar und erzeugt verschiedene Services für die unterschiedlichen Funktionen der Figur. Etwa verfügt ein Imp über Services für das Verwalten seiner Animationen, seiner Sprites, seines aktuellen Berufs, seiner Sounds usw.
