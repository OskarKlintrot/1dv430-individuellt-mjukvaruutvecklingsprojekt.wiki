|PB |Uppgift|Status|Skattad tid|
|--:|-------|------|----------:|
| 8|Fortsätt strukturera Wikin|Pågående|1|
| 9|Skriv iterationsplan 4 och reflektera kring iteration 3| |1|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr| |1|
|15|Bygg ut applikationen till att omfatta 6 kanaler| |6|
|13|Lägg till en varning om Arduino inte kommunicerar med databasen| |2|
|12|Gör WPF-applikationen "touch-vänlig"| |1|
|17|Research kring inloggning i ASP.NET| |3|
|…|…|…|…|
| |Summa| |15|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
| 9|Skriv iterationsplan 4 och reflektera kring iteration 3| |1|1|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr|Löpande|1|0.5|
|15|Bygg ut applikationen till att omfatta 6 kanaler|Färdig|6|4|
|12|Gör WPF-applikationen "touch-vänlig"|Färdig|1|3|
|17|Research kring inloggning i ASP.NET|Påbörjat|3|3|
|…|…|…|…|…|
| |Summa| |15|11,5|
| |Tid sedan föregående iteration| | |46|
| |Tid totalt i projektet| | |57.5|

## Reflektion kring iteration 3
Denna veckan har systemet byggts ut till att omfatta 6 kanaler. Hårdvaran består nu av 6 lysdioder som kan tändas och släckas med hjälp av webbapplikationen. Även "temperaturavläsningarna" (slumpade tal) läses av och lagras i databasen. WPF-applikationen har byggts om så att inmatningar via tangentbordet inte längre är nödvändiga utan com-port och baud rate väljs via var sin combobox. Com-portarna uppdateras mot datorns tillgängliga portar varje gång användaren trycker på comboboxen. Det som återstår på WPF-appen är att inställningarna ska sparas när man stänger ner appen, det ska gå att välja att starta appen automatiskt vid start av Windows och vid fel ska ett mail skickas iväg istället för att en alert-ruta dyker upp. I mån av tid vill jag även implementera ett gränssnitt i fullskärmsläge för att justera värmen i de olika rummen samt att ett felmeddelande ska loggas i databasen om avläst värde dröjt längre än vanligt. WebForms applikationen ser mer eller mindre likadan ut som tidigare, bortsett från att mobile master site har inaktiverats. Det som återstår att göra är att implementera en inloggning och en visning av historiska data med hjälp av en graf.