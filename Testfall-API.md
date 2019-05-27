## Testfall API

OBS: Notera millisekunder samt slack workspace i kommentarsfältet för varje API-test
Se till att middleware som kontrollerar att requesten kommer från rätt klient inte är aktivt under testning med Postman om ej annat anges.

### Testfall 1  - Hämta alla Slackanvändare.

ID: API1

Berör krav: F2, F9

Förkrav
*   Servern skall vara igång på “localhost:5000”.
*   Postman skall vara installerat.

Indata: URL ”localhost:5000/api/employees”

Utdata: Ett JSON-objekt skall visas i bodyn och ge en statuskod 200.

Varje användarobjekt skall innehålla: ```id, real_name, images(icon och pic), team(id, name, handle, channels, users)```

Genomförande:
1. Starta Postman och välj GET
2. Skriv in ```[http://localhost:5000](http://localhost:5000)/api/employees``` i request URL fältet.
3. Klicka på knappen “Send”

***


### Testfall 2  - Notifiera person och team.

ID: API2

Berör krav: F2, F4, F6, F9

Förkrav
*   Servern skall vara igång på “localhost:5000”.
*   Postman skall vara installerat.

Indata: 

URL: ”localhost:5000/api/notify”

Body: ```{“name”: “testman”, visitor: “visitor”, “channelId”: “CHDBED3DF” }```

Utdata: Personen som söks, samt alla i dennes team ska få meddelande i Slack om att någon söker specifik person (med det userId’t som är angett) och få möjlighet att acceptera notifieringen. Meddelandet skickas till teamets slack-kanal.

Genomförande:
1. Starta Postman och gör en POST.
2. Skriv in ```[http://localhost:5000](http://localhost:5000)/api/notify``` i request URL fältet.
3. Mata in ```{“userId”: “UHGBX6H96” , “visitor”: “visitor”, “channelId”: “CHDBED3DF”}``` i bodyn.
4. Välj format “raw”.
5. Välj sedan JSON(application/json).
6. Klicka på knappen “Send”.
7. Verifiera statuskod 200.
8. Öppna Slack, verifiera att meddelandet har nått rätt kanal och att personen är taggad.
9. Tryck "Accept". Verifiera att meddelandet byter text till att "[Ditt användarnamn] är på väg att öppna". Kontroller att detta meddelande försvinner efter 5 sekunder. 

***

### Testfall 3  - Notifiera “fallback”-kanal i Slack.

ID: API3

Berör krav: F3

Förkrav
*   Servern skall vara igång på ```localhost:5000```.
*   Postman skall vara installerat.
*   Gör Testfall 2 fram till och med steg 8.

Indata:
Utdata: Vald fallback-kanal ska få meddelande i Slack om att någon söker specifik person och alla i kanalen får möjlighet att acceptera eller avvisa notifieringen. .

Genomförande:
1. Vänta 30 sekunder efter att meddelnadet kommit till teamets kanal.
2. Kontrollera att meddelandet ändras till "Förfrågan har gått ut till kanal [fallback-channel]"
3. Kontrollera att det meddelandet försvinner efter 5 sekunder.
4. Kontrollera att meddelandet gåt ut till den fallback-kanal som angetts.
5. Tryck "Accept" på meddelandet i fallback-kanalen.
6. Kontrollera att meddelandet ändras till "[Ditt användarnamn] är på väg att öppna"
7. Kontrollera att det meddelandet försvinner efter 5 sekunder.
***

### Testfall 4 - Hämta alla teams.

ID: API4

Berör krav: F9, F2

Förkrav
*   Servern skall vara igång på ```localhost:5000```.
*   Postman skall vara installerat.

Indata: 

URL: ```localhost:5000/api/teams```

Utdata: Ett JSON-objekt kommer presenteras med alla slack-teams och en statuskod: 200.

Genomförande:
1. Starta Postman och välj GET.
2. Skriv in ```[http://localhost:5000](http://localhost:5000)/api/teams``` i request URL fältet.
3. Klicka på knappen “Send”

***


### Testfall 5 - Skicka meddelande till client via websocket vid accept-svar.

ID: API5

Berör krav: F2, F4, F6, U4

Förkrav
*   Servern skall vara igång på “localhost:5000”.
*   Postman skall vara installerat.
*   Testfall 2.

Indata: Klicka på alternativet “Accept”.

Utdata: Klienten skall presentera att en person är påväg. 

Genomförande:
1. Öppna slack, gå in på kanalen från testfall 2.
2. Ett “block” skall visas med en knapp med texted “Accept”.
3. Klicka på “Accept”.
4. Klienten skall presentera med att “användare x” är påväg att öppna.
5. Kontrollera att svaret i postman har med en länk till person profilbild på Slack.

***


### Testfall 6 - Skicka meddelande vid lågt batteri.

ID: API6

Berör krav: F12

Förkrav:
*   Servern skall vara igång på “localhost:5000”. 
*   Postman skall vara installerat.

Indata: ```localhost:5000/api/deviceInfo” body:{“message”: ”Batterinivå låg” }```

 

Utdata: Klienten kommer att skicka en notis till angiven Slack-kanal att batteriet på hårdvaran är låg och behöver laddas. Av admin utvalda personer skall även bli taggade i meddelandet.

Genomförande:
1. Starta Postman och välj POST.
2. Skriv in  ```localhost:5000/api/deviceInfo``` i request URL fältet.
3. Ange rätt parametrar i body(skicka som JSON).
4. Tryck på knappen “Send”.
5. Öppna Slack.
6. Ett meddelande om att hårdvaran har en låg batterinivå skall presenteras.

***


### Testfall 7 - Slash-command /settings.

ID: API7

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Servern skall vara igång. 

Indata: /settings

Utdata: Meddelande från bot som get möjlighet att visa/gömma teams samt ändra "fallback"-kanal.

Genomförande:
1. Öppna slack och gå in i kanalen "nocKnoc" .
2. Skriv /settings i textfältet, och tryck på “Enter-tangenten”.
3. En lista med alla aktiva och svartlistade teams kommer att presenteras tillsmans med knappar som ger möjlighet att lägga till eller ta bort teams. Dessutom kommer en drop-down meny ge mojlighet att välja "fallback-channel"

***


### Testfall 8 - Slash-command, Göm ett team.

ID: API8

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Postman skall vara installerat
*   Servern skall vara igång. 
*   Utför testfal API7
*   Öppna settings.json i VSC.

Indata:

Utdata: Knappen för att gömma team skall ändra text till "Visa team". Det valda teamet's ID skall läggas till i settings.json under "blacklistedTeams". Inga objekt med anställda från detta team skall skickas till klient.

Genomförande:
1. Välj ett team som inte är gömt, tryck på knappen "Göm team" för det teamet.
2. Kontrollera att teamets ID har lagts till i settings.json under "blacklistedTeams".
3. Kontroller att det står "Visa team" i knappen du nyss tryckt på.
4. Öppna Postman. Hämta alla användare. (Se test API1)
5. Kontrollera att inget objekt med användare från det nyss gömda teamet är med i svaret från APIet.

***


### Testfall 9 - Slash-command, Visa ett team.

ID: API9

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Postman skall vara installerat
*   Servern skall vara igång. 
*   Utför testfal API7
*   Öppna settings.json i VSC.

Indata:

Utdata: Knappen för att visa team skall ändra text till "Göm team". Det valda teamet's ID skall tas bort från settings.json under "blacklistedTeams". Objekt med anställda från detta team skall skickas till klient.

Genomförande:
1. Välj ett team som är gömt, tryck på knappen "Visa team" för det teamet.
2. Kontrollera att teamets ID har tagits bort ifrån settings.json under "blacklistedTeams".
3. Kontroller att det står "Göm team" i knappen du nyss tryckt på.
4. Öppna Postman. Hämta alla användare. (Se test API1)
5. Kontrollera att objekt med användare från det nyss visade teamet är med i svaret från APIet.

***


### Testfall 10 - Slash-command, Fallback-channel.

ID: API10

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Postman skall vara installerat
*   Servern skall vara igång. 
*   Utför testfal API7
*   Öppna settings.json i VSC.

Indata: 

Utdata: Drop-down listan skall visa den nyss valda kanalen. Den valda kanalens ID skall skrivas till settings.json under "fallbackChannel". Det tidiagare fallback-channel-ID't skall försvinna från "fallbackChannel". Notifiering om att någon är vid dörren skall visas i vald fallback-channel om ingen i det sökta teamet har svarat på 30 sekunder. 

Genomförande:
1. Välj ett annat team än det förvalda i drop-down listan.
2. Kontrollera att ID't under "fallbackCHannel" har bytts ut till det valda teamets ID. 
3. Öppna Postman, gör test API3
4. Kontrollera att meddelandet gått vidare till nyss vald Fallback-channel

***
### Testfall 11 - API-nyckel.

ID: API11

Berör krav: F10

Förkrav:
*   Slack skall vara öppnat.
*   Postman skall vara installerat
*   Servern skall vara igång. 
*   Middleware för att kontrollera API-nyckel skall vara aktivt

Indata: 
```loclahost:5000/api/notify```
```loclahost:5000/api/employees```
```loclahost:5000/api/teams```
```loclahost:5000/api/deviceinfo```

Genomförande:
1. Öppna Postman. 
2. Gör en get/post på varje URL specificerade under "Indata"
3. Kontrollera att samtliga requests svarar med statuskod 403.

***

