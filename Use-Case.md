# Front End

Vi har tidigt i projektet tagit fram ett antal use cases för att få en bredare förståelse över hur systemet kommer att fungera. Dessa har hjälpt oss identifiera möjliga krav och funktionalitet samt en del testfall. Dessa use cases kommer att uppdateras vid eventuella ändringar.

## UC1 Besökare vill kontakta någon


### Primär aktör

Besökare


### Förkrav: 



*   Applikationen måste vara igång
*   Applikationen måste ha åtkomst till servern


### Efterkrav



*   Systemet skall presenterar ett meddelande om att personen är på väg 


### Huvudscenario



1. En person vill kontakta en anhörig
2. Systemet frågar "Vem är du"?
3. Användaren väljer "Jag är en besökare"
4. Systemet presenterar folk att kontakta
5. Användaren väljer en person.
6. Systemet presenterar ett meddelande om att personen är kontaktad


### Alternativa Scenarion



*   1a Ingen internetanslutning/API-problem
1. Systemet presenterar ett telefonnummer till växeln.
*   2a Personen väljer ett felaktigt alternativ.
1. Personen klickar på tillbaka knappen
2. Fortsätt från main scenario steg 2. 
*   5a. Användaren vet inte namnet på personen den ska besöka
1. Användaren trycker på texten "Vet du inte vem du söker, klicka här!"
2. Systemet berättar att en person är kontaktad.




## UC2 Företagskontakt


### Primär aktör

Affärspartner


### Förkrav: 



*   Applikationen måste vara igång
*   Applikationen måste ha åtkomst till servern


### Efterkrav



*   Systemet skall presenterar ett meddelande om att personen är på väg 


### Huvudscenario



1. Användare vill träffa en person på företaget
2. Systemet frågar användaren “Vem är du?”
3. Användaren väljer “Företagspartner”
6. Systemet presenterar en lista på de personer användaren kan kontakta
7. Användaren väljer en person
8. Systemet presenterar ett meddelande om att personen är kontaktad


### Alternativa Scenarion



*   1a Ingen internetanslutning/API-problem
1. Systemet presenterar ett telefonnummer till växeln.
*   3a Personen väljer ett felaktigt alternativ.
1. Personen klickar på tillbaka knappen
2. Fortsätt från main scenario steg 2. 
*   7a. Användaren vet inte vem den söker
1. Användaren trycker på texten "Vet du inte vem du söker, klicka här!"
2. Systemet presenterar ett meddelande om att någon är på väg

	




## UC3 Anställd som glömt nycklar/kort


### Primär aktör

Anställd


### Förkrav: 



*   Applikationen måste vara igång
*   Applikationen måste ha åtkomst till servern


### Efterkrav



*   Systemet skall presenterar ett meddelande om att personen är på väg 


### Huvudscenario



1. Anställd har glömt nycklar/kort och ska in
2. Systemet frågar användaren “Vem är du?”
3. Användaren väljer “Anställd”
4. Systemet presenterar en lista med alla team
5. Användaren väljer vilket team den jobbar i
6. Systemet presenterar ett meddelande om att personen är kontaktad


### Alternativa Scenarion



*   1a Ingen internetanslutning/API-problem
1. Systemet presenterar ett telefonnummer till växeln
*   3a Personen väljer ett felaktigt alternativ.
1. Personen klickar på tillbaka knappen
2. Fortsätt från main scenario steg 2. 
*   5a Den anställda jobbar inte i ett team.
1. Användaren väljer “övrigt”*.
2. Systemet presenterar ett meddelande om att någon är på väg

        



## UC4 Försäljare


### Primär aktör

Försäljare


### Förkrav: 



*   Applikationen måste vara igång
*   Applikationen måste ha åtkomst till servern


### Efterkrav



*   Systemet skall presenterar ett meddelande om att personen är på väg 


### Huvudscenario



1. Användare vill träffa en person på företaget
2. Systemet frågar användaren “Vem är du?”
3. Användaren väljer “Besökare”
4. Systemet frågar “Vilket företag kommer du ifrån?
5. Användaren skriver in vilket företag den kommer ifrån
6. Systemet presenterar ett meddelande om att personen är kontaktad


### Alternativa Scenarion



*   1a Ingen internetanslutning/API-problem
1. Systemet presenterar ett telefonnummer till växeln
*   3a Personen väljer ett felaktigt alternativ.
1. Personen klickar på tillbaka knappen
2. Fortsätt från main scenario steg 2.


## UC4 Ingen i kontaktat team svarar i tid


### Primär aktör

Besökare


### Förkrav: 



*   Applikationen måste vara igång
*   Applikationen måste ha åtkomst till servern


### Efterkrav



*   Systemet skall presenterar ett meddelande om att någon är på väg 


### Huvudscenario



1. En person vill kontakta en anhörig
2. Systemet frågar "Vem är du"?
3. Användaren väljer "Jag är en besökare"
4. Systemet presenterar folk att kontakta
5. Användaren väljer en person.
6. Systemet presenterar ett meddelande om att personen är kontaktad
7. Besökare får inget svar på 1 min
8. Systemet presenterar att person och team inte svarar och att alla anställda nu är kontaktade


### Alternativa Scenarion



*   1a Ingen internetanslutning/API-problem
1. Systemet presenterar ett telefonnummer till växeln
*   3a Personen väljer ett felaktigt alternativ.
1. Personen klickar på tillbaka knappen
2. Fortsätt från main scenario steg 2. 
*   8a Ingen av alla anställd svarar i tid	
1. Systemet presenterar ett telefonnummer till växeln



