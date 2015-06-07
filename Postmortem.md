# Värmereglering, av Oskar Klintrot 2015-06-07
## Abstrakt
Målet med detta projekt var att kunna reglera värmen i en fastighet via webben, dels med hjälp av en webbapplikation och dels med hjälp av en Google kalender. Genomförandet har varit i form av ett proof of concept, systemet har alltså inte installerats och driftsatts skarpt. Målet nåddes genom att en webbapplikation kommunicerade med en databas och en desktopapplikation som kommunicerade med dito databas, en Google kalender och med hårdvaran i form av en Arduino. Projektet var helt klar genomförbart, även om hårdvaran med fördel borde gå att byta ut mot en Raspberry Pi 2 när Windows 10 IoT Core släpps.
#### Nyckelord
*Web Forms, WPF, Arduino, MS SQL, automation, reglersystem*

***

## Inledning och bakgrund
Inom ramarna för detta projekt byggdes ett system för att reglera värmen i en fastighet. Systemet består av fyra delar; en databas, en webbapplikation, en desktopapplikation och hårdvara. Databasen är en MS SQL 2014, webbapplikationen är skriven i ASP.NET 4.5 Web Forms, desktopapplikationen är skriven i Windows Presentation Foundation och hårdvaran består av en Arduino med 6 lysdioder.
### Webbapplikationen
Webbapplikationen har tre sidor med möjlighet till att integrera med systemet. Den första är en kontrollpanel där användaren kan se vilka rum som värmen är till eller från i, temperaturen i de olika rummen samt om värmen regleras automatiskt eller manuellt. Om värmen regleras automatiskt så regleras temperaturen utifrån händelser i Google kalendern. Regleras värmen manuellt kan användaren själv ändra om värmen ska vara till eller från. Nästa sida presenterar historiska temperaturer för användaren. Först får användaren välja    

## Positiva erfarenheter


## Negativa erfarenheter


## Sammanfattning

