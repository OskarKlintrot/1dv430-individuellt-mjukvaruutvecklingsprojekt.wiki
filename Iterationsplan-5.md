|PB |Uppgift|Status|Skattad tid|
|--:|-------|------|----------:|
|8|Fortsätt strukturera Wikin|Pågående|0.5|
|9|Skriv iterationsplan 6 och reflektera kring iteration 5| |1|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr| |0.5|
|18|Rensa bort alla MessageBox.Show i WPF appen och skicka istället ett mail vid fel för att förhindra att applikationen stoppar vid fel| |3|
|21|Visa historiska data i form av en graf| |6|
|19|Spara inställningarna när man stänger desktop-appen| |2|
|20|Starta wpf-appen vid start av windows| |2|
|…|…|…|…|
| |Summa| |15|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|9|Skriv iterationsplan 6 och reflektera kring iteration 5| |1|1|
|21|Visa historiska data i form av en graf| |6|13|
|…|…|…|…|…|
| |Summa| | |14|
| |Tid sedan föregående iteration| | |63.5|
| |Tid totalt i projektet| | |77.5|

## Reflektion kring iteration 5
På grund av min oförmåga att bryta ner uppgiften "*21. Visa historiska data i form av en graf*" till mindre uppgifter så havererade min tidsplan fullständigt denna iterationen igen. Lite naivt trodde jag att det mesta skulle vara löst när jag fick igång mitt "Hello world"-ajax i slutet av förra iterationen. Ha! Eftersom jag inte hårdkodar något och inte på förhand vet hur många rum som servern ska behandla blir allt mest ett enda loopande igenom datan om rummen. Det är dock intressant och riktigt klurigt! Än så länge är dock mer eller mindre allt O(n2) (tror jag), vilket känns mindre bra. Jag vet dock inte hur jag ska lösa det så det får vara till i sommar. Det som har hänt sedan sist är att användaren kan bocka i vilka rum som användaren vill se, mellan vilka datum och vilken skala (u.e just nu) som användaren vill få tillbaka datan i. På servern plockar applikationen ut datan för rummen under rätt tidsperiod, sparar rummets namn, avrundar alla datum och tider uppåt till närmsta 10-tal (ska ersättas med skalan), dubbletter i tid raderas (ingen avrundning sker, också ett projekt till sommaren om tid finnes) och alla tider kopieras in i en array. Det som är kvar att göras i databehandlingen är att spara temperaturerna i en array som matchar tidsaxeln. Detta för att kunna läsa in datan enkelt till ett Google Chart som skapas på klienten när axaj-anropet kommer tillbaka. Än så länge vet jag inte riktigt hur det ska gå till men det är nästa iterations bekymmer.