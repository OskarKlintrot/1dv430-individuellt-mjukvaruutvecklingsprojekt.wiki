|PB |Uppgift|Status|Skattad tid|
|--------|-------|------|----------:|
|8|Fortsätt strukturera Wikin|Pågående|1|
|3, 11|Porta koden till WPF och refaktorera koden i så att den är uppbyggd enligt 5-lagers principen| |3|
|3|Bygg ut WPF-applikationen så den kommunicerar med databasen|Pågående|4|
|10|Research kring automatisera testning av WPF-applikationen| |2|
|3, 10|Skriv/automatisera testning av WPF-applikationen| |3|
|7|Påbörja kravspecifikationen| |1|
|9|Skriv iterationsplan 2 och reflektera kring iteration 1| |1|
|…|…|…|…|
| |Summa| |15|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|8|Fortsätt strukturera Wikin|Pågående|1|0|
|3|Porta koden till WPF och refaktorera koden i så att den är uppbyggd enligt 5-lagers principen|Färdigt|3|5.5|
|3|Bygg ut WPF-applikationen så den kommunicerar med databasen|Färdigt|4|5|
|10|Research kring automatisera testning av WPF-applikationen|Färdigt|2|1|
|3, 10|Skriv/automatisera testning av WPF-applikationen|Ej påbörjat|3|0|
|7|Påbörja kravspecifikationen|Ej påbörjat|1|0|
|9|Skriv iterationsplan 2 och reflektera kring iteration 1|Färdigt|1|1|
|…|…|…|…|…|
| |Summa| |15|12.5|
| |Tid sedan föregående iteration| | |21|
| |Tid totalt i projektet| | |33,5|

## Reflektion kring iteration 1
Det första av den här veckans två största projekt har varit att göra om WinForms-applikationen till en mer modern WPF-applikation och samtidigt separera koden enligt 5-lagers principen. Den andra biten bestod i att få till kommunikationen med databasen. Det tog längre tid än planerat, trots att tiden var väl tilltagen. Det som tog tid var dels att få till valideringen (bland annat att få igång data annotations i en desktop-applikation) och dels att bryta ut klasserna som hörde till kommunikationen med databasen att göra i ett eget bibliotek. Detta gjordes för att kunna använda samma klasser senare till WebForms-applikationen. Värt att nämnas är att vid separeringen av koden vid portningen till WPF så gjordes klassen för seriell kommunikation om till en singleton klass, detta tog också upp en del tid och bidrog till att den planerade tiden inte räckte till. Tanken på att det absolut inte får implementeras mer än en instans som använder serieporten hade inte dykt upp förrän i veckan. I fredags gick jag på mitt skift och har arbetat förmiddag hela helgen och uppgiften i 1ik419 skulle göras klar samtidigt, något som tyvärr har gjort att den lilla ork som har funnits kvar efter jobbet har fått gå till 1ik419 och arbetet med 1dv430 stannade upp. I veckan arbetar jag dagtid och hoppas därför få mer tid och ork över till projektet.

Något som jag borde ha gjort är att skapa en lista över funna buggar i wikin. Några har hittats och åtgärdats men tyvärr också glömts bort nu i efterhand. Därför blir dokumentationen kring testningen inkomplett.