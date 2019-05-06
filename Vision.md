# Vision

Meridium är ett konsultföretag som huvudsakligen arbetar med utveckling mot webben. De finns idag både i Kalmar och i Stockholm. Meridium Kalmar har precis flyttat till sina nybyggda lokaler där de kommer fullfölja sina planer på att expandera. På Meridiums nya byggnad i Kalmar har de idag ett problem. Deras entrédörr går endast att öppna via nyckeltagg eller från insidan och personalen befinner sig två våningar ovanför entrédörren. Detta gör att besökare idag hamnar utanför dörren där en papperslapp presenterar ett telefonnummer till Meridiums växel. 
Visionen med detta projekt är att vi ska leverera en lösning som underlättar för besökare och Meridiums anställda när besökare kommer till byggnaden. 

Systemet skall ersätta den befintliga papperslappen på entrédörren, med ett enklare och smidigare system.


### Besökaren

Det ska bli enkelt för besökaren utanför byggnaden att ta kontakt med rätt person innanför dörrarna. Besökaren ska veta hur denne ska ta kontakt med företaget även om den inte har ett namn på en person.

Systemet kommer för besökaren att presenteras via en tablet (surfplatta) och presentera en enkel guide till rätt person för besökaren för att sedan kontakta denna person via Meridiums workspace på kommunikationsplattformen Slack. Besökaren ska inte bli stående utanför om personen den söker inte är tillgänglig. Besökaren ska behöva göra max tre klick på skärmen för att göra det enklare än hur det är i nuläget. Besökaren ska även få bekräftelse på att en person är påväg för att öppna dörren. 


### Personalen

Vår vision är att denna lösning kommer att underlätta för de anställda då rätt person kommer att få notifiering i Slack när denne får besök. Detta kommer bidra till enkelhet för personal och besökare då den rätta kontakten sker redan vid ytterdörren. Personalen kommer bara behöva bli informerade av besök om besöket berör dem eller en närstående kollega. 

## Liknande lösningar


#### iLobby

iLobby är ett incheckningssystem där besökare berättar vad de ska göra samt skriver vilka de är. Denna tjänst kan skicka notiser via SMS och email till den berörda på företaget. Detta system kräver mer arbete för besökaren då besökaren behöver skriva in data i flera fält. Notiser verkar även endast gå ut till den berörda och registrerar användaren i en besöksdatabas, vilket Meridium inte har som önskemål. De önskar att besökare får kontakt med ett helt team inne på företaget och att dörren öppnas. Registreringar krävs inte eftersom det inte finns något besökssystem för Meridium. Detta system är helt klart riktat till väldigt stora företag. 

Besökaren får dock välja vem de är i tre olika alternativ:



*   Visitor
*   Contractor
*   Making a delivery

Detta kommer vi kunna ta nytta av när vi skriver vår applikation.

## Teknik

Hårdvaran kommer att vara en tablet som klarar utomhusbruk.

Systemet ska kunna kommunicera mellan besökare och personal genom att presentera ett grafiskt UI som följer Meridiums grafiska profil för kunden genom surfplattan och prata med personalen genom Slack. 

Besökaren ska enkelt kunna välja språk på applikationen (svenska/engelska).

## Baskrav
De baskrav vi indentifierat och jobbar efter är;
1. Applikationen ska underlätta för Meridiums besökare.
2. Applikationen ska underlätta för Meridiums anställda.
3. När besökare söker någon ska ett meddelande om detta skickas i Slack.
4. Meddelande om att person söks ska i första hand gå ut till den personens team, i andra hand en generell kanal. 
5. Meddelandet skall kunna besvaras av de anställda. 
6. Systemet ska vara lättare och mindre tidskrävande än den nuvarande lappen på dörren.
7. Hårdvaran ska att vara en tablet som klarar utomhusbruk.
8. Applikationen skall ha ett grafiskt UI som följer Meridiums grafiska profil.
9. Systemet ska vara säkert och inte äventyra säkerhet/känslig information på Meridium.


## Prototypbilder
![Image example of User interface](https://github.com/cccarle/nocKnoc/blob/master/UI/IMAGES.png)
