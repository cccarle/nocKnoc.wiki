# Main requirements


# Server/API



1. Skapa routes som ger alla anställda som svar.

    1.1. Hämta alla användare från Slack.


    1.2. Sortera ut relevant data.


    1.3. Svara med det sorterade objektet. 

2. Skicka notis till rätt anställd/team när någon söker.

    2.1. Skapa routes som tar emot en förfrågan om person att söka.


    2.2. Skicka meddelande till den personens team via bot.

3. Hantera svar från bot via blocks.

    3.1. Skapa route som hanterar svar från Slack.


    3.2. Validera svar.


    3.3. Skicka svar till klient via socket.id.


    3.4 Ta bort meddelandet vid Accept-svar

4. Implementera socket.io för svar till klient.

    4.1. Installera socket.io


    4.2. Emit till socket id.


    4.3. Hantera socket disconnect.

5. Skicka meddelande till flera kanaler om första teamet inte kan.

    5.1. Ta bort meddelande från bot.


    5.2. Skicka meddelande till alla kanaler via bot.

6. Skapa en adminsida.

    6.1. Installera HBS.


    6.2. Visa alla Teams med checkboxar.


    6.3. Hantera sparad data i JSON-objekt.

7. Sätta upp ett JSON-objekt som databas, som sparar inställningar.
8. Notifiera i slack när batteri är lågt

    8.1. Lägg till route för ta emot infon från klient


    8.2. Bot notifierar i general Slack-kanal om lågt batter

9. Skapa möjlighet för admin att skapa/ta bort API-nyckel.
10. Implementera API-nyckel.


## Avklarade



1. Skapa en bot för interaktion med Slack.


# Klient

### Funktionalitet 
1. Implementera "Bloc" arkitektur 
2. Skapa streams för HTTP anrop
3. Få streams informationen till presentationslagret
4. Få den sökbara listan att fungera med stream
5. Skapa navigering i applikationen
6. Refaktorera koden i "Vem är du" sidan och lägga till functionalitet
7. Visa vilket steg du är på
8. Lägga till en tillbaka-knapp
9. Lägga till funktionalitet för att byta språk
10. Lägga till sockets
11. Skapa en timer för att visa olika vyer
12. Göra en animation för visnings kortet
13. Bestämma hur länge kortet med växel numret ska visas
14. Notifiera server vid lågt batteri
15. Vid offline visa växelnummer
16. Demo video vid viloläge

### Testning

1. Lära oss testing i "Flutter" 
2. implementera tester kontiuneligt medan vi kodar


## Avklarade
1. "Vem är du" sidan är klar utan functionalitet