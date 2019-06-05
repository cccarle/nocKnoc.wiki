# Testfall, Klient


### Testfall 1  - Presentera startskärm.

ID: KLI1

Berör krav: U2, U7, R2

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.

Indata: - 

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png)

Genomförande:



1. Starta applikationen
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan


### Testfall 2  - Visa sökruta och lista användare

ID: KLI2

Berör krav: U2, U3, U7, U8

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.

Indata: Välj en av de fyra alternativen. 

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Search.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search.png)

Genomförande:



1. Klicka på en av de fyra alternativen som presenteras.
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan.


### Testfall 3  - Sök efter en specifik person.

ID: KLI3

Berör krav: U5, F2, U8, U7

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 2.

Indata: Mata in “Karl Erelöf” i sökfältet.

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%202.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%202.png)

Genomförande:



1. Mata in “Karl Erelöf” i sökfältet
2. Klicka på “Karl Erelöf” som presenteras under sökfältet.
3. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan


### Testfall 5  - Växel.

ID: KLI5

Berör krav: U2, U3, U5, U7, U8, F13, F3, F6

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 4.

Indata:

Utdata: [https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png)

Genomförande:



1. Påbörja från testfall 4 steg 2.
2. Vänta 30 sekunder.
3. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan


### Testfall 6  - Gå till föregående sida.

ID: KLI6

Berör krav: U2, U3, U5, U7, U8

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 2.

Indata:

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png)

Genomförande:



1. Klicka på pilen längst upp till vänster.
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan


### Testfall 7  - Viloläge.

ID: KLI7

Berör krav: U2, U7, U8, F15

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

LÄNKA TILL BILD/VIDEO

Genomförande:



1. Påbörja från testfall 1 steg 2
2. vänta i 1 minut.
3. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan.


### Testfall 8  - Byta språk på applikationen.

ID: KLI8

Berör krav: U2, U7, U8, F14, U1

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Tryck på den brittiska flaggan.
3. Kontrollera att all text står på Engelska.


### Testfall 9  - Kontakta någon utan att veta vem man söker.

ID: KLI9

Berör krav: U2, U7, U8, F14, U1, U6, F18, U3

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Klicka på en av de fyra alternativen som presenteras.
3. Klicka på den vita texten “Jag vet inte vem jag söker?” som finns under listan med användare.
4. Kontrollera att meddelande gått ut till fallback-kanal


### Testfall 10  - Tillbaka till startsida efter 2 min

ID: KLI10

Berör krav: U1, U7 

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Klicka på en av de fyra alternativen som presenteras.
3. Vänta 2 min


### Testfall 11  - Kunna ångra sig vid kontakt

ID: KLI11

Berör krav: U2, U7, U8, F14, U1, U6

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Klicka på en av de fyra alternativen som presenteras.
3. Klicka på “Karl Erelöf” som presenteras under sökfältet
4. Klicka på knappen med texten “Avbryt”
5. Kontrollera att listan med användare visas och inget meddelande går ut i Slack


### Testfall 12  - Efter kontakt ska startsidan presenteras

ID: KLI12

Berör krav: U2, U7, U8, F14, U1, U6

Förkrav



*   Slack ska vara installerat
*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Klicka på en av de fyra alternativen som presenteras.
3. Klicka på “Karl Erelöf” som presenteras under sökfältet
4. Vänta 3 sekunder för att kontakta Karl Erelöf
5. Öppna Slack och tryck accept på meddelandet 
6. Vänta 6 sekunder
7. Kontrollera att startsidan visas


### Testfall 13  - Visa växelnummer vid fel från API:et

ID: KLI13

Berör krav: U2, U7, U8, F14, U1, U6

Förkrav



*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1

Indata:

Utdata: 

Genomförande:



1. Påbörja från testfall 1 steg 2
2. Ändra variabeln “_apiStartpoint” i client/lib/API/api.dart till “[https://](http://invalid.com)localhost:500/api/felstavning”
3. Klicka på en av de fyra alternativen som presenteras.
4. Kontrollera att växelnumret visas i klienten.