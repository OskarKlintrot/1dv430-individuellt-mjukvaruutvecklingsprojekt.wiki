## Testfall
### Desktop
| Test | Beskrivning | Önskat utfall | Kommentar | Aktuellt |
|----|:--------------|---------------|-----------|:--------:|
| 1  | Vid klick på "Start" ska kommunikationen med Arduino startas och bekräftas visuellt | Kommunikationen startar. En bekräftelse på att allt fungerar visas, exempelvis genom att avlästa värden skrivs ut | | X |
| 1b | Avlästa värden ska sparas i databasen | Värdena sparas i databasen | | X |
| 2  | Vid klick på "Stop" ska kommunikation med Arduino avbrytas och bekräftas visuellt | Kommunikationen stoppas. Avlästa värden upphör att skrivas ut och det ska gå att starta kommunikationen igen. | | X |
| 3  | "Reset"-knappen ska avbryta kommunikationen och återställa COM-porten och baudraten till förinställt värde | Kommunkationen avbryts. COM-port ställs till COM4 och baudrate till 9600 | COM-port kan ändras beroende på vilken Arduino som används | X |
| 4  | "Light on" tänder lampan på kanal 1 och första rummet i databasen uppdateras till att värmen ska vara på | Lampan tänds. Databasen uppdateras. | | X |
| 5  | "Light off" släcker lampan på kanal 1 och första rummet i databasen uppdateras till att värmen ska vara av | Lampan släcks. Databasen uppdateras. | | X |
| 6  | "Exit" avslutar programmet | Programmet avslutas | | X |
| 7  | Värdena som kan ändras av användaren förblir sparade när användaren startar om applikationen | Värdena väljs automatiskt vid omstart av programmet | | X |
| 8  | Programmet startar om automatiskt vid omstart av datorn, om användaren valt den inställningen | Applikationen startar automatiskt vid omstart av Windows | | X |
| 9  | Vid tillagda händelser i kalendern ska värmen slås på i respektive rum. Vid borttagning ska värmen slås från | Värmen slås till och från | | X |
| 10 | Manuell reglering ska fungera | Vid manuell reglering ändras värmen på så sätt som användaren önskar | | X |

### Webb
| Test | Beskrivning | Önskat utfall | Kommentar | Aktuellt |
|------|:------------|---------------|-----------|:--------:|
| 1  | Till varje rum ska aktuell temperatur presenteras | Temperaturen presenteras | | X |
| 2  | Det ska finnas en knapp som växlar mellan att sätta på och stänga av temperaturen i aktuellt rum | Värdet i databasen uppdateras. Användaren informeras om att värmen har satts på, alternativt stängts av. | | X |
| 3  | Valda rum ska presenteras som linjer i en graf. Det ska gå att ändra datum och intervall | Datan presenteras i form av en graf | | X |
| 4  | | | | - |
| 5  | | | | - |
| 6  | | | | - |
| 7  | | | | - |
| 8  | | | | - |
| 9  | | | | - |
| 10 | | | | - |

## Testrapport
### Desktop
#### Datum
| Nr | Datum | Kommentar |
|----|-------|-----------|
| 1  | 2015-04-18 | |
| 2  | 2015-04-21 | |
| 3  | 2015-05-14 | |
| 4  | 2015-06-06 | |

#### Resultat
| Nr | Test | Önskat utfall | Kommentar |
|----|------|---------------|-----------|
| 1  | 1-6  | Ja | |
| 2  | 1-6  | Ja | |
| 3  | 1-8  | Ja | |
| 4  | 1-10  | Ja | |

### Webb
#### Datum
| Nr | Datum | Kommentar |
|----|-------|-----------|
| 1  | 2015-04-18 | |
| 2  | 2015-04-23 | |
| 3  | 2015-05-14 | |
| 4  | 2015-06-06 | |

#### Resultat
| Nr | Test | Önskat utfall | Kommentar |
|----|------|---------------|-----------|
| 1  | 1-2  | Ja | |
| 2  | 1-2  | Ja | |
| 3  | 1-3  | Ja | |
| 4  | 1-3  | Ja | |