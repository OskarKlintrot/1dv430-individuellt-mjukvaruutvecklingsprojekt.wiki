## Lista över kända buggar
|Bug|Applikation|Symptom|Status|Kommentar|
|---|-----------|-------|------|---------|
|1|WPF|Värden matades ut lika många gånger som man tryckt på "Start"|Åtgärdad|Flera events skapades men inga togs bort|
|2|WPF|Om ingen anslutning kan göras beter sig applikationen ändå som att anslutningen lyckats|Åtgärdad|
|3|WPF|Avslutas appen precis vid avläsning av serieporten kastas ett fel då ett event fortfarande är triggat|Åtgärdad|Eventet tas bort innan porten stängs|
|4|WPF|När appen startas ändras in kanalerna till rätt lägen|Åtgärdad| |
|5|Web|Värdena i grafen hamnade huller och buller|Åtgärdad|Problem med att deploya på Azure's engelskspråkiga server map datum och tid|
|6|Web|Menyn kollapsar för sent|Åtgärdad| |
|7|Desktop|Namnen i databasen gjordes om till gemener|Åtgärdad| |
|8|Desktop|Inställningarna sparades inte om de sattes med hjälp av Reset|Åtgärdad| |
|9|Desktop|Problem med att ansluta till Arduino|Åtgärdad|Problem med drivrutiner efter uppdatering|