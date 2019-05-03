## API struktur
![API Diagram](https://github.com/cccarle/nocKnoc/blob/master/resources/APIDiagram.png)
Här är en överblick på hur flödet i vårat API ser ut. Inkommande data och förfrågningar från klienten sker via HTTP. API'et skickar data till klienten i JSON-format. WebSockets hanterar notifieringen till klient när API'et tar emot data från Slack.
Controllers hanterar och sorterar data från Slack innan den skickas vidare till klient. En egen modul vi kallar Slack-API caller hanterar kommunikationen med SlacksAPI.

## Klientstruktur
![Client Diagram](https://github.com/cccarle/nocKnoc/blob/master/resources/client.png)

## Sekvensdiagram
![Sekvens-Notify](https://github.com/cccarle/nocKnoc/blob/master/resources/Sequence%20-%20Notification%20(1).png)
Sekvensdiagramet visar flödet för serversidan när en SLack-kanal blir notifierad