Ik wilde zelf het compas van de LSM303D uitlezen. Dit bleek een stuk lastigger dan gedacht. Hier beschrijf ik wat mijn werkwijze is geweest tijdens het maken van de LSM303D Controller.

Als eerste heb ik gekeken naar de source code van deze [pololu arduino lsm303](https://github.com/pololu/lsm303-arduino) library. Het bleek dat deze library gemaakt is voor allemaal verschillende type: DLH, DLM, DLHC, D. De eerste uitdaging was dus om uit te zoeken welk device ik heb. Na een kleine aanpassing van bovenstaande library kwam ik er achter dat ik de D versie heb.

Daarna ben ik de code van de pololu library zo aangepast dat hij alleen geschikt was voor het type LSM303D. Dit was het makkelijke gedeelte. Toen kreeg ik 3 waardes binnen: X, Y en Z. Dan is de grote vraag, hoe zet ik dit om naar een windrichting?

In het begin leek het dat de binnen komende waarden in het Cartesian stelsel zijn, en dat windrichtingen in het Spherical stelsel zijn. Dus heb ik een conversie toegepast die [hier](http://en.wikipedia.org/wiki/List_of_common_coordinate_transformations#From_Cartesian_coordinates) te vinden is. Om dit te testen heb ik de arduino een grafiek laten tekenen:
![grafiek](https://raw.githubusercontent.com/SijmenHuizenga/BitBot/master/afbeeldingen/xyz%20to%20rtf%20grafiek.png)
Uit deze grafiek bleek dat de conversie niet werkt. De groene lijn zou maar 1 keer mogen verspringen. Dus op zoek naar een nieuwe formule. 

Na een uitputtende analyse van de grafiek, en heel veel wiskunde vond ik mijn held: "Tanges". Dit is de uiteindelijke formule geworden

````java
float s = atan(y/x);
s = degrees(s);
if(x > 0 && y > 0){
    hoek = 90 - s;
}else if(x > 0 && y < 0){
    hoek = 90 + abs(s);
}else if(x < 0 && y < 0){
    hoek = 180 + (90 - s);
}else if(x < 0 && y > 0){
    hoek = 270 + abs(s);
}
hoek = add360(hoek, 90);
````
Het komt er op neer dat de gradensircel in 4 vlakken is verdeeld. Deze vlakken zijn de combinaties van x en y positief en negatief. Als eerste wordt de inverte tanges gedaan over y gedeeld door x. Daarna wordt door middel van die vier vlakken de uiteindelijke goed berekend.

Het heeft bloed, zweet en tranen gekost om tot deze oplossing te komen, en ik ben erg blij dat het gelukt is. Ook het verschil in grote tussen de pololu library en mijn controller was het zeker waard.