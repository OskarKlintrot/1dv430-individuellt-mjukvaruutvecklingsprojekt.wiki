## Lista över kända buggar
|Bug|Applikation|Symptom|Status|Kommentar|
|---|-----------|-------|------|---------|
|1|WPF|Värden matades ut lika många gånger som man tryckt på "Start"|Åtgärdad|Flera events skapades men inga togs bort|
|2|WPF|Om ingen anslutning kan göras beter sig applikationen ändå som att anslutningen lyckats|Åtgärdad|
|3|WPF|Avslutas appen precis vid avläsning av serieporten kastas ett fel då ett event fortfarande är triggat|Åtgärdad|Då kommunikationen avslutas tas även eventet bort|
|4|WPF|När appen startas ändras in kanalerna till rätt lägen|Felsökning pågår| |