## Testfall Klient

### Testfall 1  - Presentera startskärm.

ID: Klient 1

Berör krav: U2, U7, R2

Förkrav
*   Klienten skall köras på en emulator eller hårdvara.

Indata: - 

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png)

Genomförande:
1. Starta applikationen
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan

***


### Testfall 2  - Visa sökruta och lista användare

ID: Klient 2

Berör krav: U2, U3, U7, U8

Förkrav
*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 1.

Indata: Välj en av de fyra alternativen. 

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Search.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search.png)

Genomförande:
1. Klicka på en av de fyra alternativen som presenteras.
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan.

***


### Testfall 3  - Sök efter en specifik person.

ID: Klient 3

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

***


### Testfall 4  - Personen är inte tillgänglig.

ID: Klient 4

Berör krav: F3, F6, U5, U7

Förkrav
*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 3.

Indata:

Utdata: [https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png)

Genomförande:
1. Påbörja från testfall 3 steg 2.
2. Vänta 30 sekunder.
3. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan

***


### Testfall 5  - Växel.

ID: Klient 5

Berör krav: U2, U3, U5, U7, U8, F13

Förkrav
*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 4.

Indata:

Utdata: [https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Search%20%E2%80%93%203.png)

Genomförande:
1. Påbörja från testfall 4 steg 2.
2. Vänta 30 sekunder.
3. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan

***


### Testfall 5  - Gå till föregående sida.

ID: Klient 5

Berör krav: U2, U3, U5, U7, U8

Förkrav

*   Klienten skall köras på en emulator eller hårdvara.
*   Testfall 2.

Indata:

Utdata: 

[https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png](https://github.com/cccarle/nocKnoc/blob/master/UI/Home.png)

Genomförande:
1. Klicka på “Tillbaka” knappen
2. Kontrollera att det som visas på skärmen överensstämmer med bilden ovan

***


### Testfall 6  - Viloläge.

ID: Klient 6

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

***


### Testfall 7  - Byta språk på applikationen.

ID: Klient 7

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
