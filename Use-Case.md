# Front End
## UC1 Besökare vill kontakta någon
### Primär aktör
Besökare
### Förkrav: 
* Applikationen måste vara igång
* Applikationen måste ha åtkomst till servern
### Efterkrav
* Systemet skall presenterar ett meddelande om att personen är på väg 
## Huvudscenario
* En person vill kontakta en anhörig
* Systemet frågar "Vem är du"?
* Användaren väljer "Jag är en besökare"
* Systemet presenterar folk att kontakta
* Användaren väljer en person.
* Systemet presenterar ett meddelande om att personen är kontaktad
### Alternativt Scenarios
1a Ingen internetanslutning/API-problem
* Systemet presenterar ett telefonnummer till växeln.

2a Personen väljer ett felaktigt alternativ.
* Personen klickar på tillbaka knappen
* Fortsätt från main scenario steg 2 . 

5a Användaren vet inte namnet på personen den ska besöka
* Användaren väljer "Jag vet inte vem jag söker"
* Systemet berättar att en person är kontaktad.


## UC2 Företagskontakt
### Primär aktör
Affärspartner
### Förkrav: 
* Applikationen måste vara igång
* Applikationen måste ha åtkomst till servern
### Efterkrav
* Systemet skall presenterar ett meddelande om att personen är på väg 
## Main scenario
* Användare vill träffa en person på företaget
* Systemet frågar användaren “Vem är du?”
* Användaren väljer “Företagspartner”
* Systemet frågar “Vilket företag kommer du ifrån?*
* Användaren skriver in vilket företag den kommer ifrån*
* Systemet presenterar en lista på de personer användaren kan kontakta
* Användaren väljer en person
* Systemet presenterar ett meddelande om att personen är kontaktad
### Alternativt Scenarios
1a Ingen internetanslutning/API-problem
* Systemet presenterar ett telefonnummer till växeln.

3a Personen väljer ett felaktigt alternativ.
* Personen klickar på tillbaka knappen
* Fortsätt från main scenario steg 2. 

7a Användaren vet inte namnet på personer den söker
* Användaren väljer att den inte vet vem den söker
* Systemet presenterar ett meddelande om att någon är på väg
	

## UC3 Anställd som glömt nycklar/kort
### Primär aktör
Anställd
### Förkrav: 
* Applikationen måste vara igång
* Applikationen måste ha åtkomst till servern
### Efterkrav
* Systemet skall presenterar ett meddelande om att personen är på väg 
## Main scenario
* Anställd har glömt nycklar/kort och ska in
* Systemet frågar användaren “Vem är du?”
* Användaren väljer “Anställd”
* Systemet presenterar en lista med alla team
* Användaren väljer vilket team den jobbar i
* Systemet presenterar ett meddelande om att personen är kontaktad
### Alternativt Scenarios
1a. Ingen internetanslutning/API-problem
* Systemet presenterar ett telefonnummer till växeln

3a. Personen väljer ett felaktigt alternativ.
* Personen klickar på tillbaka knappen
* Fortsätt från main scenario steg 2. 

5a. Den anställda jobbar inte i ett team.
* Användaren väljer “övrigt”*.
* Systemet presenterar ett meddelande om att någon är på väg

## UC4 Försäljare
### Primär aktör
Försäljare
### Förkrav: 
* The application must be up and running
* The application must have access to the server
### Efterkrav
* Systemet skall presenterar ett meddelande om att personen är på väg 
## Main scenario
* Användare vill träffa en person på företaget
* Systemet frågar användaren “Vem är du?”
* Användaren väljer “Försäljare”
* Systemet frågar “Vilket företag kommer du ifrån?
* Användaren skriver in vilket företag den kommer ifrån
* Systemet presenterar ett meddelande om att personen är kontaktad
### Alternativt Scenarios
1a. Ingen internetanslutning/API-problem
* Systemet presenterar ett telefonnummer till växeln

3a. Personen väljer ett felaktigt alternativ.
* Personen klickar på tillbaka knappen
* Fortsätt från main scenario steg 2. 

