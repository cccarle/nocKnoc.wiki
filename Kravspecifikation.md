# Kravspecifikation

## FUNCTIONALITY 
 * F1.	 Hårdvaran skall ha tillgång till ström.
* F2. 	Applikationen ska notifiera anställda via slack.
* F3.	Får inte besökaren ett svar inom en viss tidsram så kommer notifikationer till en större grupp(Kalmarkanalen).
* F4.	Alla mottagare som blir notifierade ska kunna få valet att acceptera eller neka förfrågan.
* F5.	Har inte applikationen tillgång till wifi, hänvisa till växeln (utan felmeddelande).
* F6.	Notifikation ska i första hand gå ut till mottagarens team, i andra hand alla anställda.
* F7.	Kund ska kunna administrera applikationen. (lägga till/ta bort team, ge roller till anställda)
* F8.	Ingen känslig information ska finnas tillgänglig på surfplattan.
* F9.	API ska svara front-end applikationen med JSON-objekt.
* F10.	API’et ska använda sig utav API nyckel för säkerehet.
* F11. 	Administrering utav systemet ska ske via Slack “Slash commands”
* F12.	Klienten ska meddelada server vid lågt batteri på enheten, meddelande ska skickas ut till anställda om detta.
* F13. 	I sista and, om ingen accepterar att öppna, skall ett nummer till växeln presenteras på klienten
* F14.	Möjlighet att byta språk på klienten mellan svenska/engelska
* F15.	Skärmsläckare skall visas när klienten varit inaktiv i 1 min
* F16.	JSON-objekt som databas
* F17.  Vid val av anställd ska det visas en lista med teams

## USABILITY
* U1.	Systemet ska underlätta för både besökare och anställda
* U2. 	Besökaren ska förstå vad denne ska trycka på utan större eftertanke
* U3. 	Besökaren ska inte behöva klicka mer än 3 gånger för att få kontakt med någon i byggnaden
* U4.	Mottagaren/mottagaren ska med ett klick kunna bekräfta att denne fått notifikation och är på väg att öppna
* U5.	Besökaren ska få direkt feedback på skärmen att en notifiering har skickats till mottagaren/mottagarna
* U6.	Besökaren ska konfirmera att denne tryckt på rätt mottagare med val om att avbryta
* U7.	Applikationen på hårdvaran ska följa Meridiums grafiska profil
* U8.	Besökare ska få feedback på dina klick på under 1 sek
* U9.	Demo video vid viloläge

## RELIABILITY
* R1.	Hårdvaran ska vara anpassad för utomhusbruk (ljusstyrka, väder, stöld)
* R2.	Applikationen och API ska hantera eventuella fel utan att krascha.
## PERFORMANCE
* P1.	API ska efter anrop svara till front-end på under 1 sek
## SUPPORTABILITY
* S1.	Utifall hårdvaran går sönder eller stulen skall hårdvaran ligga i en rimlig prisklass.
* S2.	Koden till applikation och API skall vara väl strukturerad
* S3.	Koden ska vara väldokumenterad

