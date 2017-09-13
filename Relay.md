This page will describe how a relay works and how we can use it.

### Deelvraag 3

> Hoe werkt een relais (een elektromechanische schakelaar)?
Denk er bij deze deelvraag aan dat het gaat om het werkingsprincipe.  Het antwoord
moet ervan getuigen dat je diep hebt gegraven om de precieze werking te doorgronden.
Het antwoord is dus omvattender dan de beschrijving van het relais die opgenomen is in
deze opdrachtomschrijving.

Een relais is een op afstand bestuurbare elektronische schakelaar. In de relais onderscheidt men twee circuits; de control circuit en een load circuit.
Door een kleine stroom door de pin van de control circuit te laten lopen zal er een magnetisch veld ontstaan waardoor de load circuit ofwel opent ofwel sluit (figuur 1).

![Relais](https://raw.githubusercontent.com/legogo29/ProjectNiceAudio/master/images/relais.png)

Figuur 1 - De werking van de relais.

In figuur 1 is ook te zien dat wanneer er geen stroom door de control circuit loopt (van pin 1 naar 4) de relais al gesloten is. Dit noemen we een Normally Closed(NC) relais. Als de schakelaar open zou zijn en er geen stroom loopt door de control circuit noemen we het een Normally Open (NO) relais

___

### Deelvraag 4

>Op welke wijze kun je een relais aansturen met een microcontroller?
Denk er bij deze deelvraag om dat je niet alleen spreekt over de hardware die nodig is
om de schakelaar te activeren, maar dat je ook beschrijft
waarom
deze hardware nodig is.
Je moet dit aantonen met waarden uit de datasheets en middels een berekening laten
zien dat er voldoende stroom geleverd kan worden om het relais te bekrachtigen.  Denk er
bovendien aan dat je moet beschrijven hoe de microcontroller moet worden ingesteld om
het relais
AAN
te zetten.  Moet je de uitgang nu hoog of laag maken om het relais aan
te zetten?  Waarom?  Welke weerstandswaarden moeten R1 t/m R4 hebben in Figuur 2
(bepalen o.b.v.  gevonden waarden in datasheets)?

Om deze deelvraag te beantwoorden is de [datasheet](https://bb.inholland.nl/bbcswebdav/pid-124803-dt-content-rid-274212_1/courses/TOI-ALK-TI-2017-05-004/Relais_RY_05W_K.pdf "Datasheet relais duits") van essentieel belang.
In deelvraag 3 wordt al uitgebreid verteld hoe de relais werkt.

Het allereerste en wellicht het belangrijkste is de spoel in de control circuit een magnetisch veld te laten creëren om zo de toestand van de relais naar wens aan te kunnen passen. De stroom moet uiteraard begrensd worden. De bron waarop de microcontroller en de relais op aangesloten zijn kan een spanningsveld van 5 volt leveren. In de datasheet vinden we onder het kopje "MAGNETSYSTEM" terug dat er een spoelweerstand van 165 ohm nodig is met een tolerantie van 10%. Als we rekening houden met de [E12 reeks](https://nl.wikipedia.org/wiki/E-reeks#/media/File:E12_series_10%25_tolerance.png "Grafiek E12 reeks") zouden we er verstandig aan doen om een weerstandswaarde van 180 ohm te kiezen.

Op de [website van Microchip](http://www.microchip.com/wwwproducts/en/PIC16F887 "PIC16F887 features") onder het kopje "Features" staat dat een I/O pin maximaal 25 milliampère kan leveren.
```math
KLOPT NIET
I = V / R
I = 5000 mV / 180 000 mΩ
I = 0.0278 milliampère

KLOPT
I = V / R
I = 5 V / 180 Ω
I = 0.0278 A
```
De microcontroller kan gegarandeerd de load circuit van de relais bekrachtigen.
