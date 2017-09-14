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

In de microcontroller moet op de verandering van een van de pinnen reageren met behulp van een interupt, en er moet onthouden worden wat de staat van beide pinnen is. Wanneer pin A laag word, en pin B hoog is, word de rotary encoder met de klok mee gedraait. Wanneer pin A laag word en pin B laag is, word de rotary encoder tegen de klok in gedraait.

### Bronnen

http://howtomechatronics.com/tutorials/arduino/rotary-encoder-works-use-arduino/


![Rotary encoder time diagram](https://upload.wikimedia.org/wikipedia/commons/6/68/Quadrature_Diagram.svg "Different possibilities in a time diagram")
Figuur 4 heeft pull down, het ontwerp waar wij mee werken heeft een pullup

[Bron](http://www.automatic-rock.nl/een-rotary-encoder-uitlezen-met-een-pic/)
