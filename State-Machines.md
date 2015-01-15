De hele bitbot is in state machines gemaakt. Er zijn een aantal state machines te vinden.

Als eerste is er een algemene grote machine die op het niveau van de hele bitbot werkt:
![machien1](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Machine%20-%20%20BitBot.png)
Deze machine is zelf verklarend.  De machine roept twee andere machines aan. Als eerste is er de machine "Zoekende".

###Zoekende

![machien2](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Machine%20-%20Zoekende.png)

Eerst wordt de bitbot naar het licht gedraaid door middel van machine GoedDraaien. Daarna gaat de bitbot vooruit loppen totdat het licht begint af te nemen. Zodra het licht afneemt draait de bitbot 90 graden naar recht en wordt opnieuw de bitbot de goede kant op gedraaid door middel van machine GoedDraaien. Daarna gaat de bitbot opnieuw vooruit rijden totdat zij merkt dat het licht afneemt. Op dit moment stopt de bitbot omdat hij dan de beste lichtplek heeft gevonden.

#####GoedDraaien
De bitbot begint met zoeken naar licht. Dit doet de bitbot door eerst een klein stukje naar voren te rijden. Als er meer licht wordt ontvangen, dan weet de bitbot dat hij goed is gedraad. Als het licht minder wordt draait de bitbot 180 graden. Deze actie eindigt als de bitbot naar de lichtplek wijst. 

###Na Botsing
![machine3](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/Machine%20-%20Na%20Botsing.png)
Als er een botsing plaatsvind, dan gaat de robot achteruit, daarna draait hij 90 graden, daarna vooruit en weer 90 graden terug draaien. 