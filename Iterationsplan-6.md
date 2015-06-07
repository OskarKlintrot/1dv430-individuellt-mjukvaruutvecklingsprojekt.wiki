|PB |Uppgift|Status|Skattad tid|
|--:|-------|------|----------:|
|8|Fortsätt strukturera Wikin|Pågående|0.5|
|9|Skriv iterationsplan 7 och reflektera kring iteration 6| |1|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr| |0.5|
|18|Rensa bort alla MessageBox.Show i WPF appen och skicka istället ett mail vid fel för att förhindra att applikationen stoppar vid fel| |3|
|21|Visa historiska data i form av en graf| |10|
|…|…|…|…|
| |Summa| |16|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr| |0.5|0.5|
|17|Skapa en inloggning med ASP.NET Identity|Pågående| |3|
|21|Visa historiska data i form av en graf| |10|9|
|19|Spara inställningarna när man stänger desktop-appen| |2|1.5|
|20|Starta wpf-appen vid start av Windows|Färdigt|2|1|
|9|Skriv iterationsplan 7 och reflektera kring iteration 6| |1|1|
|…|…|…|…|…|
| |Summa| |16|16|
| |Tid sedan föregående iteration| | |92.5|
| |Tid totalt i projektet| | |108.5|

## Reflektion kring iteration 6
Äntligen! Visningen av historiska datan är färdigt! Det var mycket som skulle göras men det blev bra till slut. När jag skulle implementera att wpf-applikationen skulle skicka iväg ett mail vid problem insåg jag att det är främst vid kommunikationsfel som det är användbart men det är ingen mening med att implementera innan jag har gått över till Modbus för kommunikationen, vilket ligger utanför ramarna för den här kursen. Istället gick jag tillbaka och betade av lite från tidigare iterationer som jag inte hann med när tiden för historiken flög iväg. Nu startar applikationen vid start av Windows och inställningarna man gör sparas när man stänger ner appen.

Jag har även implementerat en inloggning. Dock fungerar den bara lokalt än så länge eftersom den kräver en databas att lagra användarna i. Antingen om jag kan använda min egna databas eller en på Azure. Smidigast vore dock att helt skippa databasen eftersom det bara är en eller två användare som ska kopplas till applikationen. Att få igång inloggning blir nästa veckas stora projekt. Det och att jobba mer med gränssnittet.