# Bausteine #

Grob unterschieden werden können die übergeordneten **Manager-Skripte**, die konzeptionell nicht an einzelne, sichtbare Objekte im späteren Spiel gebunden sind, von den **Controller-Skripten**, die das Verhalten einzelner Objekte definieren.

## Übergeordnete Komponenten (Manager) ##

Imperator setzt in den übergeordneten Komponenten auf eine modulare Struktur: diese umfasst als zentrales Element einen GameManager, der verschiedene Submodule lädt und miteinander kommunizieren lässt. Ein LevelManager, ein ImpMananger, ein InputManager, ein SoundManager und ein UIManager zählen zu diesen Komponenten.

Diese Komponenten untereinander durch Ereignisse. Umgesetzt wird dies durch ein Observer-Pattern: Jeder Manager stellt ein Listener-Interface zur Verfügung, über das sich interessierte Klassen über wichtige Ereignisse informieren lassen können. Die Registrierungen werden im GameManager vorgenommen.

## Sichtbare Komponenten (Controller) ##

Die Kommunikation zwischen einzelnen Spielobjekten findet direkt über Methodenaufrufe statt. Der Controller stellt das übergeordnete Code-Objekt eines sichtbaren GameObjects dar. Kommunizieren verschiedene Skripts miteinander, die auf unterschiedlichen GameObjects liegen, so funktioniert die Kommunikation über die Controller.

## Service ##

Ein Service ist ein untergeordnetes Skript, das von einem Controller oder Manager erzeugt und an das GameObject gebunden wird, auf dem der Controller oder Manager liegt. Es kapselt eine übersichtliche Menge an zusammengehöriger Funktionalität und umfasst durchschnittlich in etwa zwischen 100 und 300 Zeilen Quellcode.

# Aufbau #

Im Folgenden wird kurz die Logik beschrieben, die aufgerufen wird, wenn das Spiel gestartet wird. Falls jemand Interesse daran hat, das Projekt fortzuführen, so sollte er zunächst diese Reihenfolge nachvollziehen:

