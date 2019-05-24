# Projektplan


### Projektnamn (working title)

nocKnoc


### Kund

Meridium

Kontakt: [niklas.emevi@meridium.se](mailto:niklas.emevi@meridium.se)


### Uppdragstagare

David Sturesson - [ds22cx@student.lnu.se](mailto:ds22cx@student.lnu.se) 

Karl Erelöf - [ke222pf@student.lnu.se](mailto:ke222pf@student.lnu.se) 

Carl Ejnarsson - [ce222qw@student.lnu.se](mailto:ce222qw@student.lnu.se) 

Marcus Thuresson -  [m222wz@student.lnu.se](mailto:m222wz@student.lnu.se) 

Joel Carlsson - [jc222mw@student.lnu.se](mailto:jc222mw@student.lnu.se)


### Bakgrund

Meridium har idag problem med hur de hanterar besökare, när de kommer till byggnaden. 

Idag möts besökare av en papperslapp på dörren med ett telefonnummer till växeln. Detta upplever Meridium inte är ett trevligt eller smidigt kundbemötande.


### Syfte

Meridium vill att vi tar fram en lösning som underlättar proceduren för besökare att kontakta anställda inne i byggnaden vid ankomst. Besökare ska kunna välja vem de söker och denna person ska snabbt bli notifierad att någon söker denne. 

Besökaren kommer få välja deras relation till företaget och beroende på val kommer de få möjlighet att kontakta företaget, antingen genom val av person, val av arbetsgrupp eller ett förslag om de inte vet vem de ska kontakta. 


### Mål

Målet är att vi ska leverera ett system som underlättar för besökare och dess kontaktpersoner när besökare kommer till byggnaden. Systemet ska bestå av en applikation, installerad på en surfplatta som är placerad vid entrédörren. Applikationen kommer att kommunicera med ett API som utvecklas till applikationen. Detta API kommer kopplas till Meridiums workspace i det digitala kommunikationsmedlet Slack som företaget huvudsakligen använder för kommunikation internt. APIt kommer att kommunicera med medlemmar i workspacet huvudsakligen genom teamkanaler men även genom direkta meddelanden till medlemmar och mot gemensamma kanaler för alla anställda på Kalmarkontoret. 

### Resursplan

**Tidsbudget**

Gruppen har blivit tilldelade en egen arbetsplats på Meridiums kontor. Vi har kommit överens om att lägga tre fulla dagar i veckan på kontoret. Individuellt kommer vi att spendera ungefär 180 timmar på det här projektet. Varje vecka så kommer vi lägga en timme på handledning för att stämma av hur vi ligger till.

**Arbetskraft**



*   Arbetare: 5
*   Ansvarsområde: Iterationsbaserat  ansvar.
*   Roller: Platt organisation.

**Resurser för hårdvara**

För att genomföra projektet kommer vi att behöva inhandla hårdvara i forma av en tablet (surfplatta).
Surfplattan som kommer att användas är en Samsung Galaxy Tab Active 2.
Detta ser ut att vara den enda surfplatta som för en rimlig summa erhåller vatten & stöttålighet samt är drivs av Android. 
* Skärmstorlek: 8"
* Processor: Exynos 7870, 1,6Ghz, 8 kärnor
* RAM: 3GB
* Lagring: 16 GB (Stöd för microSDXC)
* IP-klass: IP68
* Medföljande OS: Android 7.1 (Nougat)



**Ramverk för front-end**

Besökaren kommer att interagera med en “Native-app” byggd i språket Dart med ramverket Flutter. Valet av språk är en effekt av det aktiva valet av ramverket Flutter. Flutter fungerar på samma vis för både iOS och Android och skapar därför ett bredare utbud av plattform. Detta avlönas om kund någon gång väljer att byta ut enheten vid entrédörren. Flutter är utvecklat av Google och är fortfarande ett nytt ramverk men har stabila versioner vilket innebär att de inte kommer tas ur bruk och sluta fungera. Likt “React Native” arbetar flutter med komponenter. Komponenterna i flutter behöver nödvändigtvis inte tas från tredje-parts paket då en välutvecklad grund av komponenter kommer med ramverket och på så vis undviks risken för paketberoenden. 

**Server hosting**

Meridium erbjuder multipla resurser för att hosta systemets server. Företaget använder Microsoft Azure i stor grad till deras projekt och har även egna servers lokalt på plats. Eftersom denna applikation inte gynnas av global uppkoppling kommer föredrar vi att produktsätta servern på Meridiums lokala server. Då kommer systemet endast behöva kommunicera över det lokala nätverket och på så vis minskar vi även risk för attacker utifrån.


### Tidplan för projektet, med milstolpar för deadlines

Varje vecka har vi handledarmöte samt leverans till kund. Nedan specificeras redan satta unika deadlines, veckovis. 

Datum för påbörjande av delmål samt mer tekniska deadlines kopplade till projektet kommer att framgå i iterationsplanen.

Mellan veckorna 15 t.o.m 21 ska varje vecka systemtestning utföras och testrapport uppdateras.

**V. 13 _Uppstart_.**

**V. 15 _Inception-fasen avslutas_**



*   Vision signerad av kund och alla projektintressenter är överens
*   Stora tekniska risker undanröjda
*   Projektet ska i storlek/tid uppskattas att vara genomförbart med tillgängliga resurser
*   Skicka material till referensgrupp för Inception (Senast Fredag 15:00)

**V. 16_ Elaboration_**



*   Presentation Inception
*   Genomför granskning och besvara frågor innan Onsdag 12:00

**V.17 _Elaboration _**



*   Gemensam vision skall presenteras och vi skall aktivt påvisa att vi klarat inception-fasen.
*   Skicka material till kursledning för Inception – Deadline 12:00 Fredag

**V.18 _Elaboration-fasen avslutas_**



*   Mjukvaruarkitektur fastställd och levererad, alla projektdeltagare är medvetna och förstår arkitekturen.
*   Alla tekniska risker undanröjda
*   Rutiner för testning fastställda
*   Projektet uppskattas att vara genomförbart med bakgrund av den fastställda mjukvaruarkitekturen.
*   Skicka material till referensgrupp för Elaboration

**V.19 _Construction_**



*   Presentation Elaboration
*   Genomför granskning och besvara frågor innan onsdag 12:00.
*   Systemets grundläggande funktionalitet och mjukvaruarkitektur visas och exekveras, vi skall aktivt påvisa att vi klarat elaboration-fasen
*   Skicka dokumentation till kursledningen för Elaboration

 

 

**V.21 _Construction-fasen avlsutas_**



*   Mjukvaran utvecklad och färdig för slutleverans.
*   Tillvägagångssätt för slutleverans överenskommen med kund.
*   Maila referentgrupp material för Construction

**V.22 _Transition_**



*   Slutligt acceptanstest genomfört och godkänt av kund.

**V.23 _Transition_**



*   Färdigställande av dokumentation (projektplan, risklista, kravspec, testspec, tidrapporter)
*   Slutleverans till kund.
*   Presentation, 4/6 10-12, 13-15

**V.24 _Avslut_**



*   _(Färdigställande av dokumentation (projektplan, risklista, kravspec, testspec, tidrapporter)_
*   _(Slutleverans till kund.)_
*   _(Presentation)_
*   Examination, deadline för slutinlämning (10/6)


### Kommunikationsplan

Vi har satt upp en Slack-kanal för intern kommunikation i gruppen. Vi har tillsammans med Meridium satt upp en annan Slack-kanal för kommunikation mellan oss och dem. 

Vi förmodar dock att dessa kanaler bara kommer användas sporadiskt, då vi kommer jobba med projektet under satta tider, på Meridium. Vi kommer därför ha en tät direktkontakt med både kund och varandra. I slutet av varje sprint kommer vi även presentera arbetet för kund. 


### Projektorganisation/Ansvarsfördelning

Projektorganisationen består utav fem campus studenter som har beslutat att inte genomföra projektet med en hierarkisk uppdelning på gruppen. Gruppen kommer att ta en platt organisations riktning där demokrati är grundpelaren. Fasta roller kommer därför inte att sättas i detta projekt, utan gruppen kommer att gemensamt delegera arbetsområden för en viss iteration. Beslutet om att driva detta projekt med en platt organisation grundades på att vi vill spegla kundens arbetssätt. Med detta beslut kommer gruppen inleda ett möte i början av varje iteration. Mötet kommer att faställa veckans arbetsuppgifter.

Detta kommer innebära att varje person har egna ansvarsområden och att dessa bestäms tillsammans för att på så vis göra en så jämn fördelning som möjligt. Om problem uppstår kommer gruppen gemensamt hitta den bästa lösningen, eller kommer den gruppmedlem som ansvarar för område ta problemet.

Vi kommer främst använda oss utav delade dokument i google docs vid dokumentation, detta passar oss bra med tanke på den platta organisationen och rörliga ansvarsområden. Dokumenten kommer i slutet av varje iteration kopieras till GitHub-wikin för att ha någon slags versionshantering på dokumenten.

Koden kommer versionshanteras via ett delat Github repo. Där vi har två branches en för server och en för klient. Arbetsdagen börjas med att alla i organisationen gör en git pull för att hämta den senaste versionen på systemet. I slutet på varje arbetsdag så mergar vi ihop de nya implementationerna och går igenom möjliga konflikter.

Det finns guider för att [installera Flutter](https://github.com/cccarle/nocKnoc/wiki/Flutter-Installation), samt [rutiner vid daglig uppstart](https://github.com/cccarle/nocKnoc/wiki/Kom-ig%C3%A5ng).

### Leverans
Leverans sker på plats i Meridiums lokaler med målet att leverera i slutet på vecka 22 efter slutligt acceptanstest. Vi gör prototypmontering vid dörren under denna vecka tillsammans med projektansvariga från Meridium. Demo av systemet sker i samband med montering och görs inför företaget vid lunch vid produktsättningsdagen. 
