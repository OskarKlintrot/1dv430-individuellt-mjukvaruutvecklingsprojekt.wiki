|PB |Uppgift|Status|Skattad tid|
|---|-------|------|----------:|
|2.1|Skapa ett enkelt Arduino-program som skickar över värden seriellt och tar emot värden| |1|
|2.2|Fortsätt med research kring att kommunicera med Arduino med Windows Forms|Pågående|2|
|2.3|Skriv en första Hello World-applikation som kommunicerar med Arduino| |3|
|4-5|Installera MSSQL och sätt upp en databas åt projektet| |3|
|3|Bygg ut Windows Forms-applikationen så den kommunicerar med databasen| |3|
|1|Färdigställ projektvisionen|Pågående|2|
|7|Påbörja kravspecifikationen| |1|
|8|Fortsätt strukturera Wikin| |1|
|9|Skriv iterationsplan 1 och reflektera kring iteration 0| |1|
|…|…|…|…|
| |Summa| |17|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|1|Färdigställ projektvisionen|Färdigt|2|1|
|8|Fortsätt strukturera Wikin|Pågående|1|2|
|-|Sätt upp tidsloggning i Toggl|Färdigt|0.5|0.5|
|2.1|Skapa ett enkelt Arduino-program som skickar över värden seriellt och tar emot värden|Färdigt|1|2|
|2.2|Fortsätt med research kring att kommunicera med Arduino med Windows Forms|Färdigt|2|1.5|
|2.3|Skriv en första Hello World-applikation som kommunicerar med Arduino|Färdigt|3|2|
|4-5|Installera MSSQL och sätt upp en databas åt projektet|Färdigt|3|2.5|
|3|Bygg ut Windows Forms-applikationen så den kommunicerar med databasen|Pågående|3|1|
|7|Påbörja kravspecifikationen|Ej påbörjad|1|
|9|Skriv iterationsplan 1 och reflektera kring iteration 0|Färdigt|1|1|
|…|…|…|…|…|
| |Summa| |16.5|13.5|
| |Tid sedan föregående iteration| | |7.5|
| |Tid totalt i projektet| | |21|

## Reflektion kring iteration 0
Den stora delen av veckans iteration har varit att få igång de olika delarna, en stor del av tiden har lagts på att få igång en utvecklingsmiljö för Arduino, installera en MSSQL Server och börja skapa en WinForms-applikation. När allt har varit igång har dock utvecklingen flutit på och en första prototyp som kommunicerar fram och tillbaka med Arduino har skapats. Nästa iteration kommer till största delen att kretsa kring att få igång (C)RU(D)-funktionalitet för WinForms-applikationen så att data från Arduino sparas ner i en databas och att värden från databasen i sin tur kan påverka Arduino. Ett första steg är att en (1) (slumpad) temperatur ska sparas ner i en tabell och värden från en tabell ska läsas av och utifrån avläst värde ska en (1) lysdiod tändas eller släckas på Arduino. Värdet är en bit som motsvarar om ett värmen i ett rum ska vara till eller från och lysdioden motsvarar således ett element.