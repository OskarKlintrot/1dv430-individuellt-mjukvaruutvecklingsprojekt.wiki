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
| 7  | | | | - |
| 8  | | | | - |
| 9  | | | | - |
| 10 | | | | - |

### Webb
| Test | Beskrivning | Önskat utfall | Kommentar | Aktuellt |
|------|:------------|---------------|-----------|:--------:|
| 1  | Till varje rum ska aktuell temperatur presenteras | Temperaturen presenteras | | X |
| 2  | Det ska finnas en knapp som växlar mellan att sätta på och stänga av temperaturen i aktuellt rum | Värdet i databasen uppdateras. Användaren informeras om att värmen har satts på, alternativt stängts av. | | X |
| 3  | | | | - |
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

#### Resultat
| Nr | Test | Önskat utfall | Kommentar |
|----|------|---------------|-----------|
| 1  | 1-6  | Ja | |
| 2  | 1-6  | Ja | |

### Webb
#### Datum
| Nr | Datum | Kommentar |
|----|-------|-----------|
| 1  | 2015-04-18 | |
| 2  | 2015-04-23 | |

#### Resultat
| Nr | Test | Önskat utfall | Kommentar |
|----|------|---------------|-----------|
| 1  | 1-2  | Ja | |
| 2  | 1-2  | Ja | |