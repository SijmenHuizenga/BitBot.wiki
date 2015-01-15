De hele bitbot is in state machines gemaakt. Er zijn een aantal state machines te vinden.

Als eerste is er een algemene grote machine die op het niveau van de hele bitbot werkt:
![machien1](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Machine%20-%20%20BitBot.png)
Deze machine is zelf verklarend.  De machine roept twee andere machines aan. Als eerste is er de machine "Zoekende".
![machien2](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Machine%20-%20Zoekende.png)

##GoedDraaien
De bitbot begint met zoeken naar licht. Dit doet de bitbot door eerst een klein stukje naar voren te rijden. Als er meer licht wordt ontvangen, dan weet de bitbot dat hij goed is gedraad. Als het licht minder wordt draait de bitbot 180 graden. Deze actie eindigt als de bitbot naar de lichtplek wijst. 

##Zoekende