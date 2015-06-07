|PB |Uppgift|Status|Skattad tid|
|--:|-------|------|----------:|
|8|Fortsätt strukturera Wikin|Pågående|0.5|
|9|Skriv iterationsplan 5 och reflektera kring iteration 4| |1|
|16|Fortsätta skriva testfall och testa applikationen minst 2 ggr| |0.5|
|17|Research kring inloggning i ASP.NET| |2|
|18|Rensa bort alla MessageBox.Show i WPF appen och skicka istället ett mail vid fel för att förhindra att applikationen stoppar vid fel| |2|
|21|Visa historiska data i form av en graf| |5|
|19|Spara inställningarna när man stänger desktop-appen| |2|
|20|Starta wpf-appen vid start av windows| |2|
|…|…|…|…|
| |Summa| |15|

## Tidsrapport
|PB|Uppgift|Status|Skattad tid (h)|Verklig tid (h)|
|---|-------|------|----------:|----------:|
|9|Skriv iterationsplan 5 och reflektera kring iteration 4| |1|1|
|21|Visa historiska data i form av en graf| |5|5|
|…|…|…|…|…|
| |Summa| | |15|
| |Tid sedan föregående iteration| | |63.5|
| |Tid totalt i projektet| | |78.5|

## Reflektion kring iteration 4
Iteration 4 har varit en total katastrof. Veckan var mycket tuff "privat", eller vad man nu ska kalla arbetet som gör att jag kan betala mat och hyra under tiden jag studerar. En tidigare konflikt nådde något av en kulmen då vissa individer inom organisation tydligen är ofelbara och kritik leder till hot och repressalier från arbetsgivarens sida. En inte alltför sund kultur och jag ser otroligt mycket fram emot att få göra min sista dag i augusti inför min studieledighet nästa läsår. I förra veckan kom dessutom besked om att halva verket ska läggas ner på grund av dålig ekonomi (vilket förvisso inte var någon överraskning men likväl ett tufft besked) i förtid. Sen fick jag dessutom arbeta skift halva veckan fram till klockan 23.00 på fredag, vilket inte direkt gjorde att orken till att plugga ökade. Kort och gott, en riktig jävla skitvecka som ledde till pinsamt få timmars studerande.

Om vi lämnar arbetslivet och går över till något betydligt roligare och intressantare, nämligen programmering, så insåg jag att Chart Control i asp.net-ramverket inte riktigt var vad jag hade hoppats på och istället skulle behöva använda mig av JavaScript istället. Detta gjorde att mina 5 timmar som jag hade avsatt till att ta fram graferna för historiska data blev väl lågt istället för, som jag trodde, väl tilltaget. Så istället för en ren ASP.NET-lösning så får jag först skriva ut de rum som finns i databasen i form av kryssrutor som användaren kan kryssa i och sedan bekräfta med en knapp att han vill få se graferna. Då läser klienten av vilka kryssrutor som är ikryssade. Så långt är allt löst och det som händer i applikationen då är att ett ajax-anrop görs till en C#-metod (WebMethod) på servern som, just nu, returnerar klockslaget och användarens namn, om användaren fyllt i det. Detta ska bytas ut mot att det som returneras är historiska data för just de rum 30 dagar tillbaka i tiden. Så småningom ska även tiden gå att ställa in. Datan ska sedan presenteras med hjälp av Chart.js. Där jag befinner mig just nu är alltså att det som ska skickas till servern är ett JSON-objekt med vilka rum som användaren vill ha data för. Det hela blir mycket omständligare än jag hade trott men å andra sidan betydligt mer lärorikt också.