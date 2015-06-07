# Värmereglering, av Oskar Klintrot 2015-06-07
## Abstrakt
Målet med detta projekt var att kunna reglera värmen i en fastighet via webben, dels med hjälp av en webbapplikation och dels med hjälp av en Google kalender. Genomförandet har varit i form av ett proof of concept, systemet har alltså inte installerats och driftsatts skarpt. Målet nåddes genom att en webbapplikation kommunicerade med en databas och en desktopapplikation som kommunicerade med dito databas, en Google kalender och med hårdvaran i form av en Arduino. Projektet var helt klar genomförbart, även om hårdvaran med fördel borde gå att byta ut mot en Raspberry Pi 2 när Windows 10 IoT Core släpps.
#### Nyckelord
*Web Forms, WPF, Arduino, MS SQL, FullCalendar.io, Google Calendar API, automation, reglersystem*

***

## Inledning och bakgrund
Inom ramarna för detta projekt byggdes ett system för att reglera värmen i en fastighet. Systemet består av fyra delar; en databas, en webbapplikation, en desktopapplikation och hårdvara. Databasen är en MS SQL 2014, webbapplikationen är skriven i ASP.NET 4.5 Web Forms, desktopapplikationen är skriven i Windows Presentation Foundation och hårdvaran består av en Arduino med 6 lysdioder.
### Webbapplikationen
Webbapplikationen har tre sidor med möjlighet till att integrera med systemet. Den första är en kontrollpanel där användaren kan se vilka rum som värmen är till eller från i, temperaturen i de olika rummen samt om värmen regleras automatiskt eller manuellt. Om värmen regleras automatiskt så regleras temperaturen utifrån händelser i Google kalendern. Regleras värmen manuellt kan användaren själv ändra om värmen ska vara till eller från. Nästa sida presenterar historiska temperaturer för användaren. Först får användaren välja vilka rum som vederbörande vill se temperaturer för, vilket tidsspann och vilken skala som ska användas. Därefter bekräftar användaren och webbapplikationen presenterar grafer med temperaturerna med hjälp av Google Charts. Graferna är interaktiva och användaren kan zooma och scrolla i graferna. På den sista sidan används [FullCalendar.io](http://FullCalendar.io) för att presentera en Google kalender så att kalendern som styr temperaturerna är lätt tillgänglig.
### Desktopapplikationen
Kommunikationen med Arduino och Google kalendar sköter desktopapplikationen. Den uppdaterar även databasen med temperaturer från Arduino samt styr värmeregleringen utifrån kalendern. Applikationen är enkel och avskalad och består bara av några få inställningar, som hur långt före ett event som värmen ska sättas på, och två textrutor där man kan se vad som läses av på serieporten och vad som finns i kalendern.
### Databasen
I databasen lagras temperaturerna samt rummen. Det som sparas om rummen är namn, senast avlästa temperatur, om värmen ska vara till eller från samt om värmen ska regleras automatiskt eller inte. Databasen beskrivs mer i detalj [här](Databas).
### Hårdvara
Hårdvaran består av en Arduino som är ihopkopplad med sex lysidoder. Tanken är att lysdioderna ska bytas ut mot reläer. Dock är det praktiskt vid utvecklingsarbetet att ha en visuell markör för om systemet fungerar eller inte. Temperaturen just nu är bara slumpmässiga siffror. Tanken är att bygga ett nätverk med noder baserade på Arduino Mini, DS18B20 (digital tempgivare) och MAX1487 (för RS485 kommunikation) där alla noder kommunicerar med de facto branschstandarden Modbus. Detta gör systemet framtidssäkert eftersom noderna mycket enkelt kan bytas ut utan att kommunikationsprotokollet behöver bytas ut. Förhoppningsvis kan även den Arduino som agerar klient i nätverket och som kommunicerar med PC:n och är kopplad till reläerna bytas ut mot en Raspberry Pi 2 med Windows 10 IoT Core. Förhoppningsvis kan Raspberry Pi 2:n agera webbserver samt köra Microsoft SQL Server 2014 for Embedded Systems. Detta skulle eliminera behovet av övrig hårdvara. Med tanke på att webbservern endast kommer att hantera ett fåtal anrop i månaden borde den klara av det utan större problem.

## Positiva erfarenheter
Arbetet med projektet har flutit på relativt bra under kursens gång. En viktig anledning till det har varit att jag började koda tidigt och fokuserade på att beta av högriskkraven så snabbt som möjligt, utan att glida iväg på några extra funktioner eller överarbeta gränssnittet för tidigt i projektet. Eftersom fokus hela tiden har legat på att klara av högriskkraven samtidigt som jag har sett till att strukturera upp min kod på ett bra sätt har det varit enkelt att när jag nått kraven backa tillbaka och bygga på funktioner och förbättra befintlig kod när jag väl hade implementerat kraven. Detta gjorde att även om det inte blev en hel drös med funktioner så nåddes till och med fler högriskkrav än planerat (att integrera kalendern låg på "Att göra i sommar"-listan) och den funktionaliteten som finns är stabil och redo för att användas skarpt.   

Jag har också haft god hjälp av dokumentationen. Jag har lyckats planera lagom mycket för att veta vad jag ska göra och vad som behöver implementeras och vilka buggar jag ska gå tillbaka och ta tag i om jag inte hunnit fixa dem direkt när jag upptäckte dem. Jag har däremot aktat mig för att ägna dokumentationen för stor del av min tid, något som annars är lätt men som går ut över implementationen av systemet.

## Negativa erfarenheter
Det främsta negativa erfarenheten har varit att arbeta och studera heltid samtidigt. De dagarna jag har arbetat på min ordinarie skiftperiod har jag knappt gjort något alls, det har varit en tillräckligt stor utmaning att hålla mig vaken. Det har gjort att jag inte alls kunnat lägga ner så många timmar som jag hade önskat och därmed inte heller kunnat ta projektet så långt som jag hade velat. Den främsta biten jag önskar jag hade kunnat lägga ner tid på är att ha gjort kontrollpanelen helt med JavaScript och uppdaterat den kontinuerligt med AJAX-anrop, så som jag gjort med graferna (som jag dock inte uppdaterar kontinuerligt). En annan snygg sak hade varit att få till det så att eventet som triggat värmen skrivs ut i samband med rummet. 

En annan

## Sammanfattning

