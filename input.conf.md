
Hier ein paar Beispiele für die input.conf.


Boolschen Parameter per Taste setzen:
Code

p set pause yes


Profil per Taste aktivieren (muss mit profile-desc="..." benannt sein):
Code

m apply-profile "test"


Parameter per Taste inkrementieren/dekrementieren (geht auch mit "multiply" statt "add"):
Code

+ add target-peak 10
- add target-peak -10