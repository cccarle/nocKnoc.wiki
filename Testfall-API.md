## Testfall API

OBS: Notera millisekunder samt slack workspace i kommentarsfältet för varje API-test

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

Utdata: Personen som söks, samt alla i dennes team ska få meddelande i Slack om att någon söker specifik person (med det userId’t som är angett) och få möjlighet att acceptera eller avvisa notifieringen. Meddelandet skickas till teamets slack-kanal.

Genomförande:
1. Starta Postman och gör en POST
2. Skriv in ```[http://localhost:5000](http://localhost:5000)/api/notify``` i request URL fältet.
3. Mata in ```{“userId”: “UHGBX6H96” , “visitor”: “visitor”}``` i bodyn
4. Välj format “raw”
5. Välj sedan JSON(application/json)
6. Klicka på knappen “Send”
7. Verifiera statuskod 200
8. Verifiera att JSON svaret lyder ```{“teamNotified”: [teamname]}```
9. Öppna Slack, verifiera att meddelandet har nått rätt kanal

***

### Testfall 3  - Notifiera “fallback”-kanal i Slack.

ID: API3

Berör krav: F3

Förkrav
*   Servern skall vara igång på ```localhost:5000```.
*   Postman skall vara installerat.
*   Gör Testfall 2
*   Notera vilket message.id som visas i terminalen efter Testfall 2 är utfört.

Indata: URL ```localhost:5000/notifyall```

Utdata: Kalmarkanalen ska få meddelande i Slack om att någon söker specifik person och alla i kanalen får möjlighet att acceptera eller avvisa notifieringen. .

Genomförande:
1. Starta Postman och gör en POST
2. Skriv in ```[http://localhost:5000](http://localhost:5000)/api/notifyall``` i request URL fältet.
3. Mata in ```{“userId”: “UHGBX6H96”, “messageId”: “[message.id]”}``` i bodyn
4. Välj format “raw”
5. Välj sedan JSON(application/json)
6. Klicka på knappen “Send”
7. Verifiera statuskod 200
8. Verifiera att JSON svaret lyder ```{“channelNotified”: kalmarkanalen}```
9. Öppna Slack, verifiera att meddelandet har nått rätt kanal
10. Kontrollera att meddelandet som skickades till Slack i Testfall 2 är borttaget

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
2. Ett “block” skall visas med två alternativ “Accept” och “Decline”.
3. Klicka på alternativet “Accept”.
4. Klienten skall presentera att “användare x” är påväg.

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


### Testfall 7 - Slash-command, lista alla teams.

ID: API7

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Servern skall vara igång. 

Indata: /teams

Utdata: I Slack kommer alla aktiva teams att listas.

Genomförande:
1. Öppna slack och gå in på kanalen “everyone”.
2. Skriv /teams i textfältet, och tryck på “Enter-tangenten”.
3. En lista med alla aktiva och svartlistade teams kommer att presenteras. 

***


### Testfall 8 - Slash-command, svartlista ett team.

ID: API8

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Servern skall vara igång. 

Indata: ```/blacklist “#123```

Utdata: Skall presenteras att teamet har blivit svartlistat. Teamet skall försvinna från “active teams”.

Genomförande:
1. Öppna slack och gå in på kanalen “everyone”.
2. Skriv ```/blacklist “#123``` i textfältet, och tryck på “Enter-tangenten”.
3. Meddelandet “#123” is now added in the blacklist kommer att presenteras.
4. Fortsätt från testfall 7 steg 2.
5. “#123” skall listas under “blacklist teams”.

***


### Testfall 9 - Slash-command, lägg till ett team.

ID: API9

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Servern skall vara igång. 

Indata: /addTeam test

Utdata: Skall presenteras att teamet är tillagt.

Genomförande:
1. Öppna slack och gå in på kanalen “everyone”.
2. Skriv ```/addTeam “#test``` i textfältet, och tryck på “Enter-tangenten”.
3. Meddelandet “#test is now added in active teams” kommer att presenteras.
4. Fortsätt från testfall 7 steg 2.
5. “#test” skall listas under active teams.

***


### Testfall 10 - Slash-command, ta bort svartlistat team.

ID: API10

Berör krav: F11

Förkrav:
*   Slack skall vara öppnat.
*   Servern skall vara igång. 

Indata: ```/blacklist remove #test```

Utdata: Skall presentera “#test is now removed from blacklist”.

Genomförande:
1. Öppna slack och gå in på kanalen “everyone”.
2. Skriv ```/blacklist remove``` “#test” i textfältet, och tryck på “Enter-tangenten”.
3. Meddelandet “#123 is now removed from blacklist” kommer att presenteras.
4. Fortsätt från testfall 7 steg 2.
5. “#test” skall listas under active teams.

***
