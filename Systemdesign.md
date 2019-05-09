## Tekniker

**Front-end**

[hej](www.google.com)
<table>
  <tr>
   <td>Språk
   </td>
   <td> 

[Dart](https://dart.dev/guides)
   </td>
  </tr>
  <tr>
   <td>Ramverk
   </td>
   <td> 

[Flutter](https://flutter.dev/docs)
   </td>
  </tr>
  <tr>
   <td>State management 
   </td>
   <td>

[Bloc](https://pub.dev/packages/flutter_bloc)
   </td>
  </tr>
  <tr>
   <td>Emulation
   </td>
   <td>Android Studio
   </td>
  </tr>
  <tr>
   <td>Kod editor
   </td>
   <td>Visual Studio(live share)
   </td>
  </tr>
  <tr>
   <td>Versionshantering
   </td>
   <td>Git/GitHub
   </td>
  </tr>
</table>


**Back-end**


<table>
  <tr>
   <td>Språk
   </td>
   <td>

[NodeJS](https://nodejs.org/en/docs/)
   </td>
  </tr>
  <tr>
   <td>Ramverk
   </td>
   <td>

[Express.js](https://expressjs.com/)
   </td>
  </tr>
  <tr>
   <td>Lagring
   </td>
   <td>JSON object
   </td>
  </tr>
  <tr>
   <td>API
   </td>
   <td>

[Slack](https://api.slack.com/)
   </td>
  </tr>
  <tr>
   <td>Kod editor
   </td>
   <td>Visual Studio (live share)
   </td>
  </tr>
  <tr>
   <td>Kodstandard
   </td>
   <td>

Enligt [JavaScript Standard Style](https://standardjs.com/)
   </td>
  </tr>
  <tr>
   <td>Versionshantering
   </td>
   <td>Git/GitHub
   </td>
  </tr>
</table>


**Dokumentation**


<table>
  <tr>
   <td>Text Editor
   </td>
   <td>Google Docs
   </td>
  </tr>
  <tr>
   <td>Delning
   </td>
   <td>Google Drive
   </td>
  </tr>
  <tr>
   <td>Versionshantering
   </td>
   <td>Github wiki
   </td>
  </tr>
</table>


**Hårdvara**


<table>
  <tr>
   <td>Typ
   </td>
   <td>Tablet (Surfplatta)
   </td>
  </tr>
  <tr>
   <td>Märke
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Funktionella hårdvarukrav
   </td>
   <td>WiFi
<p>
>= 2x2GHz processor
<p>
>= 2 GB RAM 
   </td>
  </tr>
  <tr>
   <td>Icke-funktionella hårdvarukrav
   </td>
   <td>Tål utomhusbruk
   </td>
  </tr>
  <tr>
   <td>Operativsystem
   </td>
   <td>Android 8 (eller senare)
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


**Slack**


<table>
  <tr>
   <td>Workspace
   </td>
   <td>Meridium
   </td>
  </tr>
  <tr>
   <td>Användartyp
   </td>
   <td>App/Bot
   </td>
  </tr>
  <tr>
   <td>Interaktion från system
   </td>
   <td>API
   </td>
  </tr>
  <tr>
   <td>Interaktion från företag
   </td>
   <td>Formulär i kanalflöde
   </td>
  </tr>
</table>

## API struktur
![API Diagram](https://github.com/cccarle/nocKnoc/blob/master/resources/APIDiagram.png)
Här är en överblick på hur flödet i vårat API ser ut. Inkommande data och förfrågningar från klienten sker via HTTP. API'et skickar data till klienten i JSON-format. WebSockets hanterar notifieringen till klient när API'et tar emot data från Slack.
Controllers hanterar och sorterar data från Slack innan den skickas vidare till klient. En egen modul vi kallar Slack-API caller hanterar kommunikationen med SlacksAPI.

## Klientstruktur
![Client Diagram](https://github.com/cccarle/nocKnoc/blob/master/resources/client.png)

## Sekvensdiagram
![Sekvens-Notify](https://github.com/cccarle/nocKnoc/blob/master/resources/Sequence%20-%20Notification%20(1).png)
Sekvensdiagramet visar flödet för serversidan när en Slack-kanal blir notifierad