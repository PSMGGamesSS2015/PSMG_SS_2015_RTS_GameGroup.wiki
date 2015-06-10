# Grundstruktur #

Grob unterschieden werden können die übergeordneten Manager-Skripte, die konzeptionell nicht an einzelne, sichtbare Objekte im späteren Spiel gebunden sind, von den Controller-Skripten, die das Verhalten einzelner Objekte definieren.

## Übergeordnete Komponenten (Manager) ##

Imperator setzt in den übergeordneten Komponenten auf eine modulare Struktur: diese umfasst als zentrales Element einen GameManager, der verschiedene Submodule lädt und miteinander kommunizieren lässt. Ein LevelManager, ein ImpMananger, ein InputManager, ein SoundManager und ein UIManager zählen zu diesen Komponenten.

Über Ereignisse kommunizieren diese Komponenten untereinander. Umgesetzt wird dies durch ein Observer-Pattern: Jeder Manager stellt ein Listener-Interface zur Verfügung, über das sich interessierte Klassen über wichtige Ereignisse informieren lassen können. Die Registrierungen werden im GameManager vorgenommen.

## Sichtbare Komponenten (Controller) ##

Die Kommunikation zwischen einzelnen Spielobjekten findet (bislang) direkt über Methodenaufrufe statt.