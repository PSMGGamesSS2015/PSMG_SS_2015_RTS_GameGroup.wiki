Die Benutzeroberfläche, die in einem Level angezeigt wird, besteht aus folgenden Elementen.

# Komponenten #

![Userinterface Prototyp](http://i.imgur.com/rNJ7rxU.jpg)

* Eine braune Holzleiste soll am unteren Bildschirmrand platziert werden.
* Eine Reihe von Knöpfen dient dazu, Kobolden Berufe zuzuweisen.
* evtl. Anzeige eines Timers, für mögliche Bestenliste

# Implementierung #

Beim Laden einer Szene wird ein UserInterface-Objekt instanziiert. Der LevelManager gibt dieses an den UI-Manager weiter, der sich um das Abfangen von Nutzereingaben über Interface-Komponenten kümmert und diese über ein Listener-Interface anderen Klassen weiterleitet.