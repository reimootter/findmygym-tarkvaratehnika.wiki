# FindMyGym
### Projektiplaan
Veebikeskkonna arendus koosneb kolmest iteratsioonist, millest igaüks eraldi koosneb omakorda ärianalüüsist, süsteemianalüüsist ning arendusest ja sellega seotud tegevustest (testimine jms). Etappe on kohaldatud vastavalt olukorra muutumisele.
### Tehnoloogiad: 
- Back-end - Spring boot
- Front-end -  React
- Andmebaas -  MySQL

# Iteratsioonid
# I iteratsioon - rakenduse FindMyGym  esialgne funktsionaalsus
### Millest tuleb alustada?
- Turuanalüüs. Põhikonkurentide leidmine ning nende disainilahenduste uurimine.
- Esialgse prototüübi loomine. Peab olema võimalik lisada uus aadress ja sobiv raadius, mille piires kasutaja omale sobiva jõusaali leida soovib.
- Esialgne veebilehe disain
### Mida saab teha kasutaja?
- Teenuseotsija saab sisestada soovitud aadressi
- Teenuseotsija näeb kaarti, kuhu aadressi sisestamisel kuvatakse ligiduses olevate jõusaalide asukohad
- Teenuseotsija näeb nimekirja jõusaalidest, mis on järjestatud kauguse järgi sisestatud aadressist
### Tööjaotus esimeses iteratsioonis:
- Githubi üles seadmine- Reimo
- Esialgse front-end prototüübi loomine: aadressi box, raadiuse box, leitud jõusaalide list- Karli
- Kaardi kuvamine veebilehel (Google My Maps), kus esialgu mõned üksikud jõusaalid peal-Andri
- Sisestatud aadressi leidmine kaardil-Reimo
- Sisestatud raadiuse järgi jõusaalide filtreerimine kaardil-Andri
- Kuvada peale filtreerimist jäänud jõusaalid listina kaardi kõrval/all-Karli
 
# II iteratsioon - rakenduse FindMyGym uuendamine ja uute funktsioonide lisamine
### Mida tuleb teha rakenduse uuendamiseks?
- Andmebaas, mis sisaldaks jõusaalide kodulehte, nime, hinnakirja, klientide hinnangut
- Peale filtreerimist jäänud jõusaalide kohta kuvada rohkem lisainfot (peale klikates avab kodulehe)
### Mida saab teha teenuseotsija?
- Teenuseotsija saab oma asukoha fikseerida seadme GPS järgi
- Teenuseotsija saab sisestada soovitud otsinguparameetrid, mille järgi tulemused filtreeritakse: jõusaali kaugus, jõusaali hind, jõusaaline hinne (teenuseotsijate pandud)
- Teenuseotsija saab valitud jõusaali kohta jätta anonüümse hinnangu, anonüümse kommentaari (reCaptcha)
# III iteratsioon

- Struktuuri täiendamine 
- Vigade parandamine
- Valmis veebilehe testimine
