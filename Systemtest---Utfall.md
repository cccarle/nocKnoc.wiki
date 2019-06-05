# Systemtest - Utfall


### Exekveringsdatum: 26/4-2019


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla Slackanvändare
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notfiera person och team
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Får statuskod 404.
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera Kalmarkanalen i Slack
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:Testfall 2 fungerar inte, kan inte hämta messageId.
   </td>
  </tr>
</table>



### Exekveringsdatum: 3/5-2019


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: team_id finns med i användarobjekten.
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Får statuskod 404.
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ingen klient att testa emot. Varningstriangel visas i Slack.
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Meddelandet lyder: undefined, personer blir dock taggade.
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, lista alla teams.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 404 client error.
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, svartlista ett team.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, lägg till ett team.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, ta bort svartlistat team.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Skärmen matchar bilden.
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Bilden överensstämmer inte, bilden har ett förifyllt namn .
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Karl Erelöf hittas ej i listan.
   </td>
  </tr>
  <tr>
   <td>KLI4
   </td>
   <td>Personen är inte tillgänglig.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Växel.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
<tr>
   <td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 4/18 
   </td>
<td colspan="1" >API: 3/10 
   </td>
   </td>
<td colspan="1" >Klient: 1/8 
   </td>
  </tr>
</table>

### Exekveringsdatum: 9/5-2019


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 2129 ms (VPN, ngrok)
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: team_id finns med i användarobjekten. 1341 ms (VPN, ngrok)
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 708 ms (VPN, ngrok)
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Workspace nocKnoc. Meddelandet lyder: undefined, personer blir dock taggade.
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, lista alla teams.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 404 client error.
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, svartlista ett team.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, lägg till ett team.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, ta bort svartlistat team.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Slash command existerar ej.
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Sök efter en specifik person.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI4
   </td>
   <td>Personen är inte tillgänglig.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Växel.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
<tr>
   <td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 7/18 
   </td>
<td colspan="1" >API: 3/10 
   </td>
   </td>
<td colspan="1" >Klient: 4/8 
   </td>
  </tr>
</table>

## Unit tests

### Exekveringsdatum: 3/5-2019

![unit](https://github.com/cccarle/nocKnoc/blob/master/resources/Sk%C3%A4rmavbild%202019-05-03%20kl.%2011.30.17.png)

![unit](https://github.com/cccarle/nocKnoc/blob/master/resources/Sk%C3%A4rmavbild%202019-05-03%20kl.%2011.30.44.png)

### Exekveringsdatum: 9/5-2019

![Unit test result](https://github.com/cccarle/nocKnoc/blob/master/resources/Sk%C3%A4rmavbild%202019-05-09%20kl.%2015.16.28.png)

### Exekveringsdatum: 5/6-2019
![https://github.com/cccarle/nocKnoc/blob/master/resources/Sk%C3%A4rmavbild%202019-06-05%20kl.%2016.49.53.png](unit test)
### Exekveringsdatum: 17/5-2019


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Meddelandet försvinner ej från team-kanal
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, /settings.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, göm ett team.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, visa ett team.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, fallback-channel
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>API11
   </td>
   <td>API-nyckel
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat.
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och sök användare
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Sök efter en specifik person.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI4
   </td>
   <td>Personen är inte tillgänglig.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Visa växel nummret vid inget svar
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI9
   </td>
   <td>Kontakta någon utan att veta vem man söker
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI10
   </td>
   <td>  Efter 2minuter komma tillbaka till start sidan
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI11
   </td>
   <td>  Kunna ångra sig vid kontakt.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI12
   </td>
   <td>Komma tillbaka till startsidan efter kontakt
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI13
   </td>
   <td>Visa växelnummer vid fel från API:et.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
<tr>
   <td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 9/24 
   </td>
<td colspan="1" >API: 6/11 
   </td>
   </td>
<td colspan="1" >Klient: 4/13 
   </td>
  </tr>
</table>



### Exekveringsdatum: 24/5-2019


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Meddelandet försvinner ej från team-kanal
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, /settings.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, göm ett team.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, visa ett team.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, fallback-channel
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API11
   </td>
   <td>API-nyckel
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Sök efter en specifik person.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Visa växel nummret vid inget svar
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI9
   </td>
   <td>Kontakta någon utan att veta vem man söker
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI10
   </td>
   <td>  Efter 2minuter komma tillbaka till start sidan
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI11
   </td>
   <td>  Kunna ångra sig vid kontakt.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI12
   </td>
   <td>Komma tillbaka till startsidan efter kontakt
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI13
   </td>
   <td>Visa växelnummer vid fel från API:et.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
<tr>
   <td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 17/24 
   </td>
<td colspan="1" >API: 11/11 
   </td>
   </td>
<td colspan="1" >Klient: 6/13 
   </td>
  </tr>
</table>

### Exekveringsdatum: 29/5-2019

Meridium workspace.


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ingen notifikation dök upp
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>FAIL
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerad.
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, /settings.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: statuskod: 500. För många kanaler.
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, göm ett team.
   </td>
   <td>FAIL
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, visa ett team.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, fallback-channel
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API11
   </td>
   <td>API-nyckel
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Fel signing key.
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Sök efter en specifik person.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Visa växel nummret vid inget svar
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI9
   </td>
   <td>Kontakta någon utan att veta vem man söker
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI10
   </td>
   <td>Efter 2minuter komma tillbaka till start sidan
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>KLI11
   </td>
   <td>  Kunna ångra sig vid kontakt.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI12
   </td>
   <td>Komma tillbaka till startsidan efter kontakt
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI13
   </td>
   <td>Visa växelnummer vid fel från API:et.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: växelnumret visas vid fel vid hämtning av användare, ej implementerat att visa fel vid post
   </td>
  </tr>
<td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 9/23 
   </td>
<td colspan="1" >API: 2/11 
   </td>
   </td>
<td colspan="1" >Klient: 7/12 
   </td>
  </tr>
</table>



### Exekveringsdatum: 3/6-2019

Meridium workspace.


<table>
  <tr>
   <td>ID
   </td>
   <td>Namn
   </td>
   <td>Utfall 
   </td>
   <td>Testare
   </td>
  </tr>
  <tr>
   <td>API4
   </td>
   <td>Hämta alla teams.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API1
   </td>
   <td>Hämta alla slackanvändare.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API2
   </td>
   <td>Notifiera person och team
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API3
   </td>
   <td>Notifiera “fallback-kanal” i Slack
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API5
   </td>
   <td>Skicka meddelande till client via websocket vid accept-svar.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API6
   </td>
   <td>Skicka meddelande vid lågt batteri.
   </td>
   <td>FAIL
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerad.
   </td>
  </tr>
  <tr>
   <td>API7
   </td>
   <td> Slash-command, /settings.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API8
   </td>
   <td> Slash-command, göm ett team.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>API9
   </td>
   <td>Slash-command, visa ett team.
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API10
   </td>
   <td>Slash-command, fallback-channel
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>API11
   </td>
   <td>API-nyckel
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar:
   </td>
  </tr>
  <tr>
   <td>KLI1
   </td>
   <td>Presentera startskärm.
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI2
   </td>
   <td>Visa sökruta och lista användare
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI3
   </td>
   <td>Sök efter en specifik person.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI5
   </td>
   <td> Visa växel nummret vid inget svar
   </td>
   <td>PASS
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI6
   </td>
   <td> Gå till föregående sida.
   </td>
   <td>PASS
   </td>
   <td>DS
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI7
   </td>
   <td> Viloläge.
   </td>
   <td>FAIL
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI8
   </td>
   <td>  Byta språk på applikationen.
   </td>
   <td>FAIL
   </td>
   <td>JC
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: Ej implementerat
   </td>
  </tr>
  <tr>
   <td>KLI9
   </td>
   <td>Kontakta någon utan att veta vem man söker
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI10
   </td>
   <td>Efter 2 minuter komma tillbaka till start sidan
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI11
   </td>
   <td>  Kunna ångra sig vid kontakt.
   </td>
   <td>PASS
   </td>
   <td>KE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI12
   </td>
   <td>Komma tillbaka till startsidan efter kontakt
   </td>
   <td>PASS
   </td>
   <td>MT
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: 
   </td>
  </tr>
  <tr>
   <td>KLI13
   </td>
   <td>Visa växelnummer vid fel från API:et.
   </td>
   <td>PASS
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td colspan="4" >Kommentar: växelnumret visas vid fel vid hämtning av användare, ej implementerat att visa fel vid post
   </td>
  </tr>
<td colspan="1" >Godkända tester: 
   </td>
 <td colspan="1" >Total: 20/23 
   </td>
<td colspan="1" >API: 10/11 
   </td>
   </td>
<td colspan="1" >Klient: 10/12 
   </td>
  </tr>
</table>
