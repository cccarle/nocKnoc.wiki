### Intressenter


<table>
  <tr>
   <td>Intressent
   </td>
   <td>Mål
   </td>
  </tr>
  <tr>
   <td>Meridium
   </td>
   <td>Meridium har som mål att ha en väl fungerande applikation. Som fungerar i alla väderlag och användarvänlig.
   </td>
  </tr>
  <tr>
   <td>Utvecklare
   </td>
   <td>Vill upptäcka problem i tid och hitta lösningar till problemen
   </td>
  </tr>
  <tr>
   <td>Besökare
   </td>
   <td>Vill ha en välutvecklat User Interface som är enklare än att ringa till växeln via deras privata telefon
   </td>
  </tr>
  <tr>
   <td>Anställda
   </td>
   <td>Vill att deras besökare ska nå dem direkt och slippa ta kontakt med besökare som inte berör de själva.
   </td>
  </tr>
</table>



### Ansvarsområden


<table>
  <tr>
   <td>Titlar
   </td>
   <td>Ansvarsområde
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li>Tester 1

<li>Tester 2

<li>Tester 3

<li>Tester 4

<li>Tester 5
</li>
</ul>
   </td>
   <td>
<ul>

<li>Designa tester

<li>Exekvera tester

<li>Dokumentera testresultat 

<li>Prioriteringsnivå

<li>Skapa testdokument

<li>Identifiera verktyg
</li>
</ul>
   </td>
  </tr>
</table>



### Tidsbudget


<table>
  <tr>
   <td>Resurser
   </td>
   <td>Arbetskraft
   </td>
   <td>Tid
   </td>
  </tr>
  <tr>
   <td>Testare
   </td>
   <td>5
   </td>
   <td>30hx5
   </td>
  </tr>
</table>



### Verktyg

Detta är verktygen vi kommer att använda oss utav under testningen.


<table>
  <tr>
   <td>Verktyg
   </td>
   <td>Version
   </td>
   <td>Syfte
   </td>
  </tr>
  <tr>
   <td>Postman
   </td>
   <td>
   </td>
   <td>HTTP förfrågnings verktyg.
   </td>
  </tr>
  <tr>
   <td>Jest
   </td>
   <td>
   </td>
   <td>Javascript testing
   </td>
  </tr>
  <tr>
   <td>Flutter
   </td>
   <td>
   </td>
   <td>DART testing
   </td>
  </tr>
  <tr>
   <td>Slack
   </td>
   <td>
   </td>
   <td>Testa interaktionen med Slack
   </td>
  </tr>
  <tr>
   <td>Ngrok
   </td>
   <td>
   </td>
   <td>Ansluta specificerad port på localhost till internet
   </td>
  </tr>
</table>



### Prioriteringsnivå



1. Usability testing
2. Compatibility testing
3. Unit testing
4. Security testing


### Strategi

Vår ambition med den automatiska testningen är att merparten av den implementerade koden ska testas vid varje uppstart utav applikationen. Huvudfokus med den automatiska testningen är att försöka säkerställa att applikationen är buggfri och hanterar fel på korrekt sätt. 

De manuella testerna sker löpande varje vecka och kommer vara huvudfokus när det kommer till testning då Usability-testing är vår högst prioriterade testnivå. Vi kommer även att försöka få personer som ej är med i utvecklingen utav applikationen att utföra användartester för att säkerställa användarvänligheten och hitta eventuella gömda buggar.

Den eller de som implementerar en modul/funktionalitet/krav skall också skriva tester till dessa. 

Systemtest kommer att exekveras i slutet av varje iteration. Utfallen av testerna kommer att presenteras i en tabell där vi specificerar vem som har exekverat testet, datum då vi utförde testet och vilket test.


Testerna vara tydligt knutna till kravspecifikationen. 

Eventuella buggar hanteras genom issues i Github. Den som upptäcker buggen ansvarar för att en issue skapas. 
