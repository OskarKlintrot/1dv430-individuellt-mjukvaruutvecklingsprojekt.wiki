|PB |Uppgift|Status|Skattad tid|
|---|-------|------|----------:|
|8|Fortsätt strukturera Wikin|Pågående|1|
|3, 10|Skriv/automatisera testning av WPF-applikationen|Ej påbörjat|5|
|6|Ta fram en första version av en webb-applikation som kommunicerar med databasen| |5|
|7|Påbörja kravspecifikationen|Ej påbörjat|1|0|
|9|Skriv iterationsplan 3 och reflektera kring iteration 2| |1| |
|…|…|…|…|
| |Summa| |13|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|8|Fortsätt strukturera Wikin|Pågående|1|0.5|
|3, 10|Skriv/automatisera testning av WPF-applikationen|Kontinuerligt|5|1|
|6|Ta fram en första version av en webb-applikation som kommunicerar med databasen|Färdigt|5|9|
|7|Påbörja kravspecifikationen|Kontinuerligt|1|1|
|9|Skriv iterationsplan 3 och reflektera kring iteration 2|Färdigt|1|1|
|…|…|…|…|…|
| |Summa| |13|12.5|
| |Tid sedan föregående iteration| | |33.5|
| |Tid totalt i projektet| | |46|

## Reflektion kring iteration 2
Iteration blev planerad till ett fåtal timmar då jag jobbade fredag till fredag och därför på förhand tog höjd för att jag helt enkelt inte skulle orka studera så mycket. Tack vare låga förväntningar blev det enklare att sätta sig och faktiskt göra det lilla jag hade planerat att göra. I tidsrapporten syns två poster som sticker ut; testerna och webb-applikationen. Tidigare research tillsammans med denna iterations research kom fram till slutsatsen att enhetstestning av applikationen kräver väldigt mycket mer kunskaper än jag har då en så stor del av systemet kretsar kring kommunikation med en databas och seriell kommunikation, något jag inte har skrivit tester för tidigare. Dessutom är applikationen så enkel att enhetstestning i det här fallet kostar mer än det smakar. Jag lägger hellre mer tid på att implementera mer funktioner än testning då det ger mer värde för kunden. Därför skrev jag istället en lista med tester som kan göras manuellt i det grafiska gränssnittet för att se till att applikationen fortfarande fungerar. Lämpligtvis utförs alla testerna mitt i kommande iterationer samt i slutet för att säkerställa att allt fortfarande fungerar som tänkt. 

Den andra posten som inte alls stämmer med den uppskattade tiden var att ta fram en första webb-applikation. Själva programmerandet tog 6 timmar, lite längre än jag hade uppskattat men å andra sidan kom jag längre än förväntat också. Att kunna använda samma DAL och BLL som desktop-applikationen sparade mycket tid! Efter att webb-applikationen fungerade lokalt tog det dock 3 timmar att publicera den. Jag hade helt glömt bort att arbetet skulle publiceras och hade därför inte skrivit med det i iterationsplanen. Dock insåg jag att det är bäst att göra det så tidigt som möjligt för att bli av med högriskkrav i ett så tidigt skede som möjligt. Tack vare detta är alla högriskkrav avklarade och jag kan i fortsättningen fokusera mer på att implementera fler funktioner i mina båda applikationer.