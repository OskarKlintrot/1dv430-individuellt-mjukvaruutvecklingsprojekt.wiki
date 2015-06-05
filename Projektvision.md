## Bakgrund och problembeskrivning
I dagsläget finns bra och stabila styrsystem för fastigheter som går att koppla upp mot internet. Problemet är att de är väldigt dyra och många gånger saknas möjlighet att logga vad som har hänt i systemet, till exempel temperatur och när element har satts igång. Detta projekt syftar till att ta fram en enkel grundmodell när det gäller hårdvaran och loggningen och att ta fram en mer omfattande modell när det kommer till själva gränssnittet för styrsystemet.

## Baskrav
* Temperaturen ska gå att övervaka lokalt på en kiosk och på distans via webben `OBS! Ingen övervakning har skapats för WPF-applikationen då den måste portas till UWP och anpassas för Windows 10 IoT Core`
* Temperaturen ska loggas över tid
* Diagram över temperaturen ska finnas tillgängliga
* Systemet ska vara så enkelt att använda att även användare utan någon datorvana ska klara av att hantera gränssnittet
* Gränssnittet ska se "analogt" ut med knappar och lampor
* Gränssnittet ska presentera en layout över byggnaden där det tydligt ska visas i vilka rum som värmen är på
* Vid omstart efter spänningsbortfall ska tidigare inställningar över vilka rum där värmen ska vara på vara sparade
* Google Kalender ska gå att använda för att styra Arduino
* Inloggning för att komma åt webbapplikationen

## Slutanvändare
Projektet syftar till att ta fram en grundläggande modell som sedan ska skalas upp till flera olika temperaturnoder och flera funktioner ska läggas till, som möjlighet till timer och synkronisering med Google Calendar, för att sedan levereras till en kyrka i Moheda där den ska reglera värmen.

## Liknande system
Det finns redan ett flertalet projekt med öppen källkod men där är de flesta i beta och baseras på php eller java. De flesta kräver fortfarande kommersiella noder dessutom och gränssnittet är sällan anpassat för äldre människor utan datorvana och med dålig syn, speciellt inte som det krävs mycket datorvana för att installera lösningarna. 

Den lösning som används idag i kyrkan är Tellstick. Nackdelen med Tellstick är att det inte finns något bra gränssnitt lokalt och att Tellstick inte loggar temperaturerna. Tellsticks noder är dessutom trådlösa vilket inte är optimalt då det innebär att batterier behöver bytas, vilket endast ett fåtal i en äldre församling vågar göra, och att det kan komma in störningar från andra systems noder. Redan idag finns störningar i systemet och efterhand som fler och fler grannar skaffar trådlösa noder kommer antagligen problemet att öka med tiden.

## Teknik
Med hjälp av mikrokontrollerkortet Arduino och ett antal temperaturnoder går det att få avläsning av temperaturen i en fastighet men web serverns funktionaliteter är väldigt begränsade. Den räcker ungefär till ett api, och dessutom krävs ett extra påbyggnadskort. När Windows 10 släpps till sommaren ska det gå att köra Windows 10 på Raspberry Pi 2, vilket förhoppningsvis innebär att man kan köra en .net-server och mssql-databas på den. Detta skulle göra det möjligt att bygga ett billigt, enkelt och litet styrsystem för att sköta värmen i en fastighet.

Att använda seriell kommunikation är väldigt enkelt tack vare biblioteken till Arduino och, så vitt undertecknad har kunnat se från tutorial's på Youtube, även i C# är det enkelt att använda sig av seriell kommunikation. I detta projektet kommer därför ett program skrivet i C# sköta kommunikationen mellan Arduino och databasen som finns på Raspberry Pi 2. Programmet ska även sköta kommunikationen mellan webbapplikationen, som innehåller det grafiska gränssnittet, och Arduino. Hur detta ska gå till är dock fortfarande oklart då undertecknads kunskaper än så länge är begränsade i frågan, en lösning skulle kunna vara att använda en tabell i databasen för att sköta kommunikationen mellan webbapplikationen och det exekverbara programmet. För att något ska hända användaren använder webbapplikation för att kommunicera med Arduino kommer en lysdiod att användas för att indikera på respektive av och motsvarande lägen kommer på något sätt att presenteras i det grafiska gränssnittet.
### Sammanfattning av tekniken
* Arduino tar hand om temperaturavläsning, programmeras i C++
* Exekverbart program i en Windows-miljö, programmeras i Windows Forms C#
* MSSQL-databas tar hand om loggningen och agerar "mellanlager" åt det exekverbara programmet och webbapplikationen
* Webbapplikation som presenterar ett grafiskt gränssnitt åt användaren, programmeras i ASP.NET Web Forms C#

## Avgränsningar
* Då Windows 10 för Raspberry Pi 2 inte finns tillgängligt kommer mjukvaran att köras på en stationär PC i en Windows 7-miljö
* Enbart en (1) temperaturavläsning kommer göras, och temperaturgivaren läses av direkt av Arduino (alltså kommer inga noder att användas)

## Idéer för framtida implementationer 
* Flera noder som kommunicerar med Arduino med RS485 används
* Webbapplikationen styr relän istället för lysdioder
* Det exekverbara programmet, databasen och webbservern körs på en Raspberry Pi 2
* Byt ut kommunikationsprotokollet till Modbus