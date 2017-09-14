This page will describe how a rotary encoder works and how we can use it.

### Deelvraag 1

> Hoe werkt een rotary encoder?
Denk er bij deze deelvraag aan dat het gaat om het werkingsprincipe.  Het antwoord moet
ervan getuigen dat je diep hebt gegraven om de precieze werking te doorgronden.  Het
antwoord is dus omvattender dan de beschrijving van de rotary encoder die opgenomen
is in deze opdrachtomschrijving.

Wanneer een rotary encoder gedraait wordt, schuiven contacten A en B (zie figuur 1) over de contacten op de encoder (de gele vlakken in figuur 1). Hierbij word een blokgolf gevormd zoals te zien is in figuur 2, waar de blauwe lijn contact A is en de oranje lijn B bij een beweging met de klok mee. In figuur 3 is de blokgolf te zijn bij een beweging tegen de klok in.

![binnenkant van een rotary encoder](img/rotaryencoder.png)
Figuur 1

![blokgolf van rotaryencoder met de klok mee](img/rotaryencoderblokgolf.png)
Figuur 2

![blokgolf van rotaryencoder tegen de klok in](img/rotaryencoderblokgolfr.png)
Figuur 3

### Deelvraag 2
> Op welke manier kan een microcontroller uit de data van een rotary encoder de stand
van de draaiknop bepalen?
Denk er bij deze deelvraag om dat je de data die een rotary encoder genereert goed
beschrijft, en dat je laat zien dat het mogelijk is om met programmacode de digitale
bitjes om te zetten naar een input-stand (standen zijn:  1, 2, 3 en 4).

In de microcontroller moet op de verandering van een van de pinnen gereageerd worden  met behulp van een Interupt On Change (IOC). Belangrijk bij het softwarematig selecteren welke input er versterkt moet worden is het van belang om de volgende gegevens paraat te hebben:
* De huidige transistor die openstaat
* De vorige direction van de rotary encoder
* De huidige direction van de rotary encoder

Voor het bepalen of de rotary encoder naar links of naar rechts gedraaid werd moeten we naar het volgende kijken.
* Als de interupt functie in gang gezet wordt en pin a dus LAAG is en pin b is HOOG, dan draaide de rotary encoder naar links.
* Als de interupt functie in gang gezet wordt en pin a dus LAAG is en pin b is LAAG, dan draaide de rotary encoder naar rechts.

We moeten enkel letten op de volgende situaties die kunnen optreden bij het bewerken van de inputs en de daarbij behorende richting van de rotary encoder
* Als Q4 HOOG is en de rotary encoder de volgende ingang wilt versterken, moeten we naar Q1.
* Als Q1 HOOG is en de rotary encoder de vorige ingang wilt versterken, moeten we terug naar Q4.

In elke andere situatie kan de ingangspoort simpel verhoogt of verlaagt worden met 1 afhankelijk van de richting van de rotary encoder.
Bij een softwarematige verandering moet niet vergeten worden dat er enkel 1 input geselecteerd mag worden. Dit betekent dat er enkel 1 transistor in saturatie mag zijn. Bij een verandering moet de vorige transistor in cut-off en de huidige transistor in saturatie.

### Bronnen

http://howtomechatronics.com/tutorials/arduino/rotary-encoder-works-use-arduino/


![Rotary encoder time diagram](https://upload.wikimedia.org/wikipedia/commons/6/68/Quadrature_Diagram.svg "Different possibilities in a time diagram")
Figuur 4 heeft pull down, het ontwerp waar wij mee werken heeft een pullup

[Bron](http://www.automatic-rock.nl/een-rotary-encoder-uitlezen-met-een-pic/)
