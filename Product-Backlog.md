# Main requirements

Vårt flödet på product backlog är att den uppgiften som är överst i listan är det mest prioriterade.

# Server/API


1. Skicka notis till rätt anställd/team när någon söker.

    2.1. Skapa routes som tar emot en förfrågan om person att söka.


    2.2. Skicka meddelande till den personens team via bot.

2. Hantera svar från bot via blocks.

    ~~3.1. Skapa route som hanterar svar från Slack. KLAR~~


    3.2. Validera svar.


    3.3. Skicka svar till klient via socket.id.


    3.4 Ta bort meddelandet vid Accept-svar

3. Implementera socket.io för svar till klient.

    4.1. Installera socket.io


    4.2. Emit till socket id.


    4.3. Hantera socket disconnect.

4. Skicka meddelande till flera kanaler om första teamet inte kan.

    5.1. Ta bort meddelande från bot.


    5.2. Skicka meddelande till alla kanaler via bot.

5. Skapa en administrationsmöjligheter med Slack commands.

    6.1. Lägg till möjlighet att välja vilka teams som ska visas i klienten.


    6.3. Hantera sparad data i settings.json.

6. Sätta upp ett JSON-objekt som databas, som sparar inställningar.
7. Notifiera i slack när batteri är lågt

    ~~8.1. Lägg till route för ta emot infon från klient - KLAR~~


    ~~8.2. Bot notifierar i general Slack-kanal om lågt batteri - KLAR~~


    8.3 Implementera Slash-commands för att ändra mottagarkanal och personer som ska taggas.


    8.4 Spara ändringar i settings.json

8. Implementera API-nyckel.

    9.1 Skapa nyckel i .env. Hasha med crypto. 


    9.2. Skapa middleware i alla routes som kollar klientens API-nyckel

9. Skapa möjlighet för admin att skapa/ta bort API-nyckel.


## Avklarade



1. Skapa en bot för interaktion med Slack.
2. Skapa route som ger alla anställda som svar.

    1.1. Hämta alla användare från Slack.


    1.2. Sortera ut relevant data.


    1.3. Svara med det sorterade objektet.

# Klient

### Funktionalitet 

1. ~~Implementera "Bloc" arkitektur~~

2. ~~Skapa streams för HTTP anrop~~

3. ~~Få streams informationen till presentationslagret~~

4. ~~Få den sökbara listan att fungera med stream~~

5. ~~Skapa ny emulator likvärdig Samsung active 2~~

6. Skapa navigering i applikationen mellan vy 1 "Vem är du" och vy 2 "Vem söker du ? 

7. Skapa olika HTTP anrop beroende på vad användaren identifierar sig som i vy 1 "Vem är du"

8. Lägga till sockets

9. Refaktorera koden i "Vem är du" sidan och lägga till funktionalitet

10. Visa vilket steg du är på

11. Lägga till en tillbaka-knapp

12. Lägga till funktionalitet för att byta språk

13. Skapa en timer för att visa olika vyer

12. Göra en animation för visnings kortet

13. Bestämma hur länge kortet med växel numret ska visas

14. Notifiera server vid lågt batteri

15. Vid offline visa växelnummer

16. Demo video vid viloläge

17. Göra klart "Vem söker du?" vyn

### Testning

1. Lära oss testing i "Flutter" 
2. implementera tester kontinuerligt medan vi kodar
3. Testa olika respons beroende på vilken knapp som trycks på i första vyn "Vem söker du?" 


## Avklarade
1. "Vem är du" sidan är klar utan funktionalitet