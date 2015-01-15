In het bestandje `BitBot.ino` begint de code. Hierin zijn de setup en loop functies te vinden.
BitBot.ino maakt gebruik van een aantal header files die zijn te vinden in de folders `controllers` en `headers`.
In het mapje controllers zitten alle hardware aansturings klasse. Deze klasse zijn ook buiten dit project los te gebruiken.
In het mapje headers zitten alle project specefieke klasse. 
De uitwerking van deze klasse (de .cpp bestanden) zijn te vinden in het mapje `src`.

Op een aantal plekken zitten variable die verandert zouden kunnen worden in het geval van een andere robot.
De variabele zijn te vinden op de plek waar de bijbehorden de code te vinden is. Het getal dat aangeeft op welke pin
de linker motor is aangesloten, is bijvoorbeeld te vinden in het bestand `headers/LocationManager.h`. De location manager is projectspecefiek.

Verder is dit project gemaakt in objecten. Hier is dus het klasse diagram:
![ClassDiagram](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Class%20Diagram.png)