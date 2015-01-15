Ik wilde zelf het compas van de LSM303D uitlezen. Dit bleek een stuk lastigger dan gedacht. Hier beschrijf ik wat mijn werkwijze is geweest tijdens het maken van de LSM303D Controller.

Als eerste heb ik gekeken naar de source code van deze [arduino lsm303](https://github.com/pololu/lsm303-arduino) library. Het bleek dat deze library gemaakt is voor allemaal verschillende type: DLH, DLM, DLHC, D. De eerste uitdaging was dus om uit te zoeken welk device ik heb. Na een kleine aanpassing van bovenstaande library kwam ik er achter dat ik de D versie heb.

Daarna ben ik alle code 