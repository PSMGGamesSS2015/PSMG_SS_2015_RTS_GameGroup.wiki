Die Benutzeroberfläche, die in einem Level angezeigt wird, besteht aus folgenden Elementen.

# Komponenten #

* Eine braune Holzleiste soll am unteren Bildschirmrand platziert werden.
* Eine Reihe von Knöpfen dienen dazu, Kobolden Berufe zuzuweisen.

# Implementierung #

Beim laden einer Szene wird ein UserInterface-Objekt instanziiert. Der LevelManager gibt dieses an den UI-Manager weiter, der sich um das Abfangen von Nutzereingaben über Interface-Komponenten kümmert und diese über ein Listener-Interface anderen Klassen weiterleitet.