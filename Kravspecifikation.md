# Kravspecifikation
[Baskraven](https://github.com/cccarle/nocKnoc/wiki/Vision#baskrav) 
som dessa krav härstammar ifrån står inom parates efter kraven.


## FUNCTIONALITY 
 * F1.	 Hårdvaran skall ha tillgång till ström. (7) ✔
* F2. 	Applikationen ska notifiera anställda via slack. (2, 3) ✔
* F3.	Får inte besökaren ett svar inom en viss tidsram så kommer notifikationer till en större grupp(Kalmarkanalen).(4,6) ✔
* F4.	Alla mottagare som blir notifierade ska kunna få valet att acceptera eller neka förfrågan. (2, 5)
* F5.	Har inte applikationen tillgång till wifi, hänvisa till växeln (utan felmeddelande). (1)
* F6.	Notifikation ska i första hand gå ut till mottagarens team, i andra hand alla anställda. (2, 4, 6) ✔
* F7.	Kund ska kunna administrera applikationen. (lägga till/ta bort team, ge roller till anställda) (2, 6) ✔
* F8.	Ingen känslig information ska finnas tillgänglig på surfplattan. (9) ✔
* F9.	API ska svara front-end applikationen med JSON-objekt. (3, 4, 5) ✔
* F10.	API’et ska använda sig utav API nyckel för säkerehet.(9) ✔
* F11. 	Administrering utav systemet ska ske via Slack “Slash commands” (1) ✔
* F12.	Klienten ska meddelada server vid lågt batteri på enheten, meddelande ska skickas ut till anställda om detta. (1,2)
* F13. 	I sista and, om ingen accepterar att öppna, skall ett nummer till växeln presenteras på klienten (1, 6)
* F14.	Möjlighet att byta språk på klienten mellan svenska/engelska (1) ❌
* F15.	Skärmsläckare skall visas när klienten varit inaktiv i 1 min (7) ❌
* F16.	JSON-objekt som databas (9) ✔
* F17.  Vid val av "anställd" som besökare, ska det visas en lista med teams (1, 2, 3)
* F18. Inkommande requests skall valideras att de kommer ifrån Slack/klient (9) ✔
* F19. API'et ska kunna kommunicera med Slacks API utan att gå över deras max-request. ✔
* F20. Perosn som söks skall taggas i meddelandet som notifierar om detta i Slack.

## USABILITY
* U1.	Systemet ska underlätta för både besökare och anställda (1, 2, 6) 
* U2. 	Besökaren ska förstå vad denne ska trycka på utan större eftertanke (1, 6)
* U3. 	Besökaren ska inte behöva klicka mer än 3 gånger för att få kontakt med någon i byggnaden (1, 6) ✔
* U4.	Mottagaren/mottagaren ska med ett klick kunna bekräfta att denne fått notifikation och är på väg att öppna (2, 5) ✔
* U5.	Besökaren ska få direkt feedback på skärmen att en notifiering har skickats till mottagaren/mottagarna (1, 6) ✔
* U6.	Besökaren ska konfirmera att denne tryckt på rätt mottagare med val om att avbryta (1) ✔
* U7.	Applikationen på hårdvaran ska följa Meridiums grafiska profil (8) ✔
* U8.	Besökare ska få feedback på dina klick på under 1 sek (1, 6) 
* U9.	Demo video vid viloläge (1, 6) ❌

## RELIABILITY
* R1.	Hårdvaran ska vara anpassad för utomhusbruk (ljusstyrka, väder, stöld) (7)  ✔
* R2.	Applikationen och API ska hantera eventuella fel utan att krascha. (1,2,6,7,9)
## PERFORMANCE
* P1.	API ska efter anrop svara till front-end på under 1 sek (1, 2, 6)
## SUPPORTABILITY
* S1.	Utifall hårdvaran går sönder eller stulen skall hårdvaran ligga i en rimlig prisklass.(7)
* S2.	Koden till applikation och API skall vara väl strukturerad (2)
* S3.	Koden ska vara väldokumenterad (2)

