# Kom igång

## Generell rutin
Arbetsdagen börjas med att alla i organisationen gör en git pull för att hämta den senaste versionen på systemet. I slutet på varje arbetsdag så mergar vi ihop de nya implementationerna och går igenom möjliga konflikter.

## Back-end


### Starta server

1. Öppna projektet i VSC. Se till att alla paket är installerade genom att skriva ```npm i``` i terminalen.
2. Skriv npm run server i terminalen.


### Ngrok-rutiner vid arbete i back-end

1. Via terminalen, starta Ngrok på port 5000. 
        
       1.1 Öppna terminal och skriv ```ngrok http 5000”```.

2. Kopiera den URL du får av Ngrok från terminalen

3. Lägg in den kopierade URL:en i [inställningarna för Slack-applikationen](https://api.slack.com/apps)

    	3.1 Under "Interactive components"


    	3.2 Under inställningarna för varje "Slash Command"

***


## Front-end

### Starta applikationen

1. Öppna Flutterprojektet i Visual Studio Code.
2. Klicka på "No Devices" längst nere i högra hörnet, välj önskad emulator.
3. Starta applikationen genom att klicka "F5" eller skriv ```flutter run``` i clientmappen i terminalen.


