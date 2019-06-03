# Main requirements

Vårt flöde på product backlog är att den uppgiften som är överst i listan är det mest prioriterade. Varje prioriterat krav är kopplat till ett/flera specifika krav.

# Server/API

~~* S9. Skapa möjlighet för admin att skapa/ta bort API-nyckel(F10).~~

* S10. Ta hand om fel och returnera felkod till klienten (R2)
    * Skapa catchblock i samtliga apiRoutes

    * Skapa Modul för felhantering

    * Skapa funktion för att hantera slack-api errors

    * Ta hand om interna kodproblem

* S7. Notifiera i slack när batterinivån är lågt(F12, F2).

    * ~~Lägg till route för ta emot infon från klient - KLAR~~


    * ~~Bot notifierar i general Slack-kanal om lågt batteri - KLAR~~


    * Implementera Slash-commands för att ändra mottagarkanal och personer som ska taggas.


    * ~~Spara ändringar i settings.json~~

* S8. (BUGG FIX) Om två personer trycker "Accept" tätt inpå, kommer meddelandet att ändras två gånger med de olika användarnamnen(U4, U5, F4, F18).


## Avklarade

* S12. ~~Tagga person som söks (F2, F4, F6, U1, F20).~~

    * ~~Lägg till @-tag vid notifiering i Slack.~~

* S11. Skapa route för "Vet ej vem jag söker"
    * Lägg till route i routes som tar emot en POST. 
    * Skicka meddelande till vald fallbackchannel om att "[Typ av besökare] är vid dörren". 

* S8. Implementera API-nyckel(F10).

    * Skapa nyckel i .env. Hasha med crypto. 

    * Skapa middleware i alla routes som kollar klientens API-nyckel

* S4. ~~Skicka meddelande till flera kanaler om första teamet inte kan(F4, F3, F6)~~

    * ~~Skicka meddelande till fallbackkanalen via bot~~
    
    * ~~Kontrollera att meddelandet i teamets kanal ändras och försvinner efter 5 sek~~
    
    * ~~Kontrollera att meddelandet i fallback kanalen ändras och försvinner efter 5 sek efter Accept~~

    * ~~Implementera Slash-command för att välja vilken kanal som är fallback~~


* S11. ~~Bygg cache-funktionalitet för requests mellan server och Slack (P1, R2, F19)~~
    * ~~Implementera tidsbegränsad cache för anrop om teams - KLAR~~

    * ~~Implementera tidsbegränsad cache för anrop om slackanvändare - KLAR~~

    * ~~Implementera tidsbegränsad cache för anrop om användare i teams - KLAR~~


* S2. Hantera svar från bot via blocks(U4, U5, F4, F18).

    * Skapa route som hanterar svar från Slack. KLAR

    * Validera svar. (middleware)

    * Ändra meddelandet vid Accept-svar

* S1. Skicka notis till rätt anställd/team när någon söker(F2, F4, F6).

    * Skapa routes som tar emot en förfrågan om person att söka.

    * Skicka meddelande till den personens team via bot.

NN. Skapa en bot för interaktion med Slack(F2, F3, F4, F6, F12). <br>
<br>
NN. Skapa route som ger alla anställda som svar(F2, F9).

    NN.1. Hämta alla användare från Slack.
    NN.2. Sortera ut relevant data.
    NN.3. Svara med det sorterade objektet.

* S5. Skapa en administrationsmöjligheter med Slack commands(F11).

    * Lägg till möjlighet att välja vilka teams som ska visas i klienten.


    * Hantera sparad data i settings.json.

* S6. ~~Sätta upp ett JSON-objekt som databas, som sparar inställningar(F7, F16).~~

* S3. ~~Implementera socket.io för svar till klient(F9, U5).~~

    * ~~Installera socket.io~~


    * ~~Emit till socket id.~~


    * ~~Hantera socket disconnect.~~

    * ~~Svara till klient med namn och bild på den som ska öppna~~

* NN. Validera POST från slack.

# Klient

### Funktionalitet 

24.Visa Växelnummer vid errors/allt utom 200 från API [visar växel vid fel av server när användare hämtas]

10.Visa vilket steg du är på(U1, U7, U2).

12.Lägga till funktionalitet för att byta språk(F14). [UI för att byta språk färdig, finns i Navbar. Funktionalitet ej implementerat]

15.Notifiera server vid lågt batteri(F12).

16.Vid offline visa växelnummer(F13).

21.Sorterbar lista

17.Demo video vid viloläge(U9).

### Testning

1. Lära oss testing i "Flutter" 
2. implementera tester kontinuerligt medan vi kodar
3. Testa olika respons beroende på vilken knapp som trycks på i första vyn "Vem söker du?" 


## Avklarade

13.Skapa en timer för att visa olika vyer(F3).

18."Vem är du" sidan är klar utan funktionalitet

1.Implementera "Bloc" arkitektur

2.Skapa streams för HTTP anrop

3.Få streams informationen till presentationslagret

4.Få den sökbara listan att fungera med stream

5.Skapa ny emulator likvärdig Samsung active

9.Refaktorera koden i "Vem är du" sidan och lägga till funktionalitet

6.Skapa navigering i applikationen mellan vy 1 "Vem är du" och vy 2 "Vem söker du ? 

11.Lägga till en tillbaka-knapp

20.Göra applikationen provisorisk fungerande till uppvsiningen

12.Göra en animation för visnings kortet(U2, U5, U4, U7).

8.Lägga till sockets(F9).

23.Vyn ska gå tillbaka till startsidan efter lyckad kontakt. 

14.Bestämma hur länge kortet med växel numret ska visas(F13).

27.Gif/emoji möjligheter skall begränsas på tangentbordet(U2, R2).

19.Göra klart "Vem söker du?" vyn(U2, U7).

7.Skapa olika HTTP anrop beroende på vad användaren identifierar sig som i vy 1 "Vem är du"(F17,F10, U5, U8).

25. Visa tydligare för besökare när person tryckt "Accept". (U1)

22.Göra klart kontaktkortet med svar från socket.io

26. (BUGG FIX) Bugg vid överdrivet tryckande på listan av anställda.
   * Fel bakgrund.