# Deze handleiding is gebaseerd op een oude versie van DeepskyLog! Indien je interesse hebt om mee te helpen om deze handleiding weer up to date te bregen, contacteer ons dan op developers@deepskylog.be

# Wat is DeepskyLog?

[DeepskyLog](http://www.deepskylog.be/) is een **gratis** online applicatie waarmee je gemakkelijk je **visuele deepsky- en kometenwaarnemingen** kan bijhouden, inclusief schetsen of tekeningen. Doordat je waarnemingen **online raadpleegbaar** zijn en meerdere waarnemers hun waarnemingen toevoegen aan dezelfde online databank, is [DeepskyLog](http://www.deepskylog.be/) ook een programma geworden waaruit je gemakkelijk waardevolle informatie kan halen zoals wat er juist te zien is van een bepaald deepskyobject met verschillende telescoopdiameters, hoeveel meer er te zien is vanop een donkere plaats en andere interessante dingen voor de actieve deepskywaarnemer.

Met [DeepskyLog](http://www.deepskylog.be/) kan je bovendien gemakkelijk je waarnemingen en waarneemlijstjes bewaren in pdf-formaat, zoekkaartjes maken en afdrukken voor deepskyobjecten, objectinformatie opzoeken enz. zodat je gemakkelijk en snel je volgende waarneemnacht kan voorbereiden.

De belangrijkste doelstellingen van [DeepskyLog](http://www.deepskylog.be/) zijn dus:

 + **Plannen en voorbereiden van een waarneemnacht**
 + **Loggen van deepsky- en kometenwaarnemingen**
 + **Vergelijken van waarnemingen met andere waarnemers**

# Functies voor alle gebruikers

> Onderstaande functies hebben enkel betrekking op de **deepskymodule** van [DeepskyLog](http://www.deepskylog.be/). Binnenkort verschijnt hier ook de handleiding voor de kometenmodule.

## Overzicht alle waarnemingen

### Lijst mode

Indien je surft naar [DeepskyLog](http://www.deepskylog.be/), krijg je op de eerste pagina automatisch een overzicht van alle waarnemingen van het laatste jaar. Dit betekent: alle waarnemingen ingegeven in [DeepskyLog](http://www.deepskylog.be/), 1 jaar teruggerekend vanaf de huidige datum.

> Je kan deze waarnemingen ook verkrijgen door in het linkermenu **Jaarwaarnemingen** te selecteren in de dropdownbox onder **Overzicht**. 
> Oudere waarnemingen worden omwille van performantieredenen niet standaard opgenomen in dit overzicht. Hiervoor moet je in het linkermenu bij **Overzicht** kiezen voor **Alle waarnemingen** uit de dropdownlijst. Het genereren van dit laatste overzicht is evenwel trager omdat het natuurlijk over een veel groter aantal waarnemingen gaat.

Elke keer dat een gebruiker van [DeepskyLog](http://www.deepskylog.be/) een waarneming toevoegt, wordt deze bovenaan de lijst van jaarwaarnemingen geplaatst. Deze lijst op de home page is dus _niet_ automatisch gesorteerd op de echte waarneemdatum omdat waarnemers soms pas (veel) later hun waarnemingen kunnen ingeven in Deepskylog.

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/overview.png)

De tabel bevat de volgende velden:

   * **Objectnaam**: het waargenomen object
   * **Sterrenbeeld**: het sterrenbeeld waarin het object zich bevindt
   * **Waarnemer**: de waarnemer die de waarneming heeft uitgevoerd
   * **Instrument**: het instrument waarmee de waarneming werd uitgevoerd (naam + diameter opening tussen haakjes)
   * **Datum**: de datum waarop de waarnemer het object bekeken heeft (DD/MM/JJJJ)
   * **D**: een link naar de details van de waarneming, eventueel aangevuld met een tekening (DT)
   * **AO**: een link naar een vergelijking van die waarneming met alle waarnemingen van hetzelfde deepskyobject

Binnen DeepskyLog is alles waarop je kan klikken in het oranje aangeduid.

> Standaard is deze lijst gesorteerd op de datum van ingave van de waarneming. Indien je de lijst wil sorteren op een andere kolom, kan je **klikken op de kolomnaam of de pijltjes links en rechts in de kolom waarop je wil sorteren** 
> Waarnemingen die meer dan 1 jaar na de waarneemdatum ingegeven worden in DeepskyLog, worden nog wel opgenomen in de algemene database maar zijn enkel zichtbaar in het overzicht van **Alle waarnemingen** (bereikbaar via het linkermenu onder Overzicht) en komen dus standaard niet voor in de lijst met jaarwaarnemingen!

Achter elke waarneming kan je kiezen om de **Details** van die specifieke waarneming te bekijken ( **D**) (eventueel aangevuld met een tekening: **DT**), of om die waarneming te vergelijken met alle waarnemingen van dat object ( **AO**).

Indien je snel de details van een waarneming in de tabel wil bekijken, kan je **vooraan een waarneming op het x-teken klikken** om de details van die waarneming te tonen. Daarmee worden de details van die waarneming in de tabel getoond op een gele achtergrond. Klikken op het minteken vooraan de waarneming of klikken op het x-teken voor een andere waarneming, sluit opnieuw het gele gedeelte met de details van die waarneming. De tooltip duidt tevens tussen haakjes aan hoeveel maal het object reeds waargenomen werd: bv. _Gezien: X(14)_ betekent dat het object reeds 14 maal werd waargenomen.

Ingelogde gebruikers zien voor sommige objecten in de lijsten een **+ teken** staan. Dit betekent dat ze het object reeds zelf waargenomen hebben. De tooltip die verschijnt door over het + teken te gaan, geeft dan het totaal aantal waarnemingen in Deepskylog, het aantal keer dat jij dat object waargenomen hebt en de datum waarop je het object voor de laatste keer waargenomen hebt: bv. Gezien: Y(110/3) 20040213. Dit betekent dat je het object reeds 3 maal hebt waargenomen (op een totaal van 110 waarnemingen in de database) en dat je het voor het laatst waargenomen hebt op 13/02/2004. Indien er vooraan in de tooltip **YD** staat, betekent dit dat je van dit object ook reeds een tekening hebt ingegeven.

> Om een volgende of vorige pagina in de lijst van waarnemingen te bekijken, kan je klikken op de **enkele pijltjes rechtsbovenaan de tabel** of op **de dubbele pijlen rechtsbovenaan de tabel** om naar het begin of het einde van de tabel met waarnemingen te gaan. Je kan ook naar een specifieke pagina springen in de lijst door het **paginanummer** in te typen in het invoerveld tussen de pijltjes en op enter te drukken.

Rechtsbovenaan de tabel wordt tevens het totale aantal nederlandstalige resultaten (waarnemingen) in de tabel getoond ten opzichte van het totale aantal waarnemingen in alle talen (na de schuine streep) samen met het aantal pagina's waaruit de tabel bestaat. Standaard worden enkel de nederlandstalige waarnemingen getoond. Indien je de waarnemingen in alle talen wil tonen, klik je rechtsbovenaan op **Toon alle talen**. Wil je enkel nederlandstalige waarnemingen bekijken, klik je terug op **Toon enkel de nederlandstalige observaties** (Toon enkel de observaties in mijn geselecteerde talen voor ingelogde gebruikers).

> Wil je enkel anderstalige waarnemingen bekijken, dan kies je in het linkermenu in de dropdownbox onder **Taal** de taal waarvan je de waarnemingen wil bekijken en klik je daarna rechtsboven op bv. **Only show observations in English** indien je Engels geselecteerd hebt als taal in de dropdown box.

Standaard worden er 25 waarnemingen per pagina getoond. Indien je het aantal waarnemingen per pagina wil veranderen, klik je op het getal rechtsbovenaan achter **Items per pagina** en geef je in het popup-venster het gewenste aantal waarnemingen per pagina in. De tabel zal zich dan automatisch aanpassen naar het opgegeven aantal. Dit kan bijvoorbeeld handig zijn voor kleine schermen waarbij je bij een te groot aantal resultaten in de lijst, te veel moet scrollen in de verticale richting.

#### Compact mode

Naast een tabeloverzicht van alle waarnemingen bestaat er ook een zogenaamde compact mode die je kan bereiken door linksbovenaan in de tabel op **Compact** te klikken. Nu worden niet enkel de basisgegevens getoond maar wordt tevens de volledige beschrijving (met eventuele tekening) getoond. Dit laat toe om snel door alle beschrijvingen van de waarnemingen te gaan zonder telkens op de details van elke waarneming afzonderlijk te hoeven klikken. Terugkeren naar het tabeloverzicht zonder beschrijvingen kan door linksbovenaan de tabel op **Lijst** te klikken.

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/compact.png)

#### Filter objecten

Door onderaan de tabel op **Filter objecten** te klikken, kan je alle objecten uit de tabel van geselecteerde waarnemingen filteren. Hierdoor krijg je een nieuw tabeloverzicht met de namen, sterrenbeelden, magnitudes, oppervlaktehelderheden en het type van de objecten die voorkomen in de tabel van geselecteerde waarnemingen. Objecten waarvan er meerdere waarnemingen voorkomen in de tabel worden natuurlijk maar 1 keer opgenomen in de uiteindelijke tabel van gefilterde objecten!

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/filter.png)

Net zoals voor de lijst van waarnemingen, kan je deze tabel sorteren op de verschillende kolommen door bovenaan op de tabelnamen te klikken of de pijltjes links en rechts ervan of door de lijst te gaan met de pijltjes bovenaan de tabel. Je kan de kolommen ook van plaats veranderen door op de pijltjes < of > te klikken om de kolom naar links of rechts te verschuiven, of de kolom verwijderen door op de X bovenaan de betreffende kolom te klikken (terug te voorschijn halen doe je door op het puntje bovenaan de verdwenen kolom te klikken). Meer info over de lijst met objecten vind je verderop in deze handleiding.

#### Download pdf-bestand

Linksonderaan de tabel van alle waarnemingen kan je klikken op **Download bestand: pdf**. Er verschijnt een popup venster waarin je de titel van het te genereren pdf-document kan ingeven. Daarna verschijnt er (na een tijdje) een verzorgd pdf-document dat een overzicht bevat van alle geselecteerde waarnemingen (één waarneming per pagina) met telkens in het groot en vet het waargenomen object, gevolgd door alle details van die waarneming (inclusief een eventuele schets of tekening). Dit is handig om bv. al jouw waarnemingen off-line bij te houden voor archief.

#### Download csv-bestand

Linksonderaan de tabel van alle waarnemingen kan je klikken op **Download bestand: csv**. Hiermee kan je een Comma Separated Value file generen met alle informatie over de waarnemingen uit de tabel. Dit CSV-bestand is niets meer dan een bestand met per lijn een waarneming uit de tabel waarbij alle velden door puntkomma's gescheiden worden. Dit bestand kan je daarna bv. in een rekenblad inlezen of gebruiken als backup voor jouw online waarnemingen. Een gelijkaardig CSV-bestand kan ook gebruikt worden om waarnemingen offline in te geven en daarna automatisch te importeren in Deepskylog. Meer info hierover vind je verderop in deze handleiding.

#### Download <OAL> bestand

Indien je onderaan de tabel op **Download bestand: <OAL>** klikt, wordt er een XML-bestand gedownload dat alle gegevens bevat van de waarnemingen in de tabel in het <OAL>-formaat. Hiermee kan je waarnemingen exporteren en daarna inlezen in andere computerprogramma's die het OAL-formaat voor het transfereren van astronomische waarnemingen ondersteunen. Op dit moment zijn dit oa. Eye&Telescope (commerciëel, demo-versie te downloaden vanop http://www.eyeandtelescope.com) en ObservationManager (gratis, te downloaden vanop http://observation.sourceforge.net/en). Meer informatie over het <OAL> (Open Astronomy Log) formaat is te vinden op http://groups.google.com/group/openastronomylog

#### Extra functionaliteiten voor geregistreerde gebruikers

Indien je een geregistreerde gebruiker bent en ingelogd bent, heb je nog meer mogelijkheden zoals My Observations ( **MO**) om een specifieke waarneming te vergelijken met _al_ _jouw_ waarnemingen van datzelfde object en Last Observations ( **LO**) om jouw _laatste_ waarneming van dat object te vergelijken met die specifieke waarneming.

Geregistreerde gebruikers kunnen linksbovenaan de tabel ook op **Vergelijk** klikken waarbij je een overzicht in 2 kolommen krijgt met links de waarneming en rechts (indien je dat object reeds eerder waargenomen hebt) je laatst ingevoerde waarneming (instrument, datum en beschrijving) van datzelfde object ter vergelijking. Deze 'Vergelijk mode' laat je toe om snel waarnemingen te vergelijken met jouw meest recente waarneming van hetzelfde object.

Tevens kan je enkel die waarnemingen tonen van de talen die je ingesteld hebt in jouw persoonlijke profiel (via Toevoegen/Wijzigen > Persoonlijke data). Dit kan je doen door op **Toon enkel de observaties in mijn geselecteerde talen** te klikken rechtsbovenaan de tabel.

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/loggedin.png)

Vooraan elke waarneming, staat er naast het x- of +-teken voor geregistreerde gebruikers ook soms een extra **!-teken**. Dit teken duidt aan dat de waarneming nog niet gelezen werd door jezelf. Door hierop te klikken, duid je aan dat je de waarneming reeds gelezen hebt en je deze dus niet meer wil zien in het overzicht van **Nieuwe waarnemingen**. Meer info hierover vind je verderop in deze handleiding.

### Zoeken naar waarnemingen

Voor het zoeken naar specifieke waarnemingen klik je in het linkermenu onder Overzicht op de knop **Zoek waarnemingen**. Je krijgt dan een uitgebreid zoekformulier waarin je beperkingen op het uiteindelijke resultaat kan opleggen. Het formulier is opgebouwd uit 4 delen, gescheiden door horizontale rulers:

> 1. Beperkingen mbt het object, type, sterrenbeeld, magnitude etc.
> 1. Beperkingen mbt waarnemer, instrument, datum
> 1. Beperkingen mbt waarneemplaats, grensmagnitude etc.
> 1. Beperkingen mbt taal, beschrijving en zichtbaarheid

Vul je een of meerdere velden in, dan wordt de resultatenlijst beperkt tot die waarnemingen die aan alle voorwaarden voldoen. Hoe meer velden je invult, hoe minder waarnemingen er over het algemeen overeenkomen met de door jou opgegeven beperkingen.

Enkele voorbeelden:

#### Zoeken naar alle waarnemingen van M 3 met behulp van een instrument kleiner dan 25 cm

> * Selecteer **M** in de dropdownbox naast **Objectnaam** en vul in het tekstvak ernaast **3** in
> * Bij **Maximum diameter** instrument typ je **250** en selecteer je **mm** in de dropdownbox
> * Klik op **Zoek waarnemingen**

Met deze query kan je snel zien wat er met een bepaalde diameter zichtbaar is van een bepaald deepsky object.

#### Zoeken naar waarnemingen van planetaire nevels met de beschrijving ''centrale ster'' in

> * Selecteer in de dropdownbox **Type Planetaire nevel**
> * Vul in het vakje naast **Beschrijving** bevat **centrale ster** in
> * Klik op **Zoek waarnemingen**

Je krijgt een overzicht van alle waarnemingen van planetaire nevels waarvan de beschrijving het woord ''centrale ster'' bevat. Dit is interessant om bv. een idee te krijgen van planetaire nevels waarvan de centrale ster zichtbaar is.

> Als er iemand ''de centrale ster is niet zichtbaar'' heeft geschreven, wordt dit ook in de resultatenlijst opgenomen!

### Details van een waarneming bekijken

Om de details van een waarneming te bekijken, moet je in het tabeloverzicht met waarnemingen op **D** (of DT in het geval klikken op het einde van de lijn met de betreffende waarneming. Je krijgt dan een pagina met alle details van het waargenomen object met daaronder de details van die specifieke waarneming (waarnemer, object, plaats, instrument, beschrijving (met eventuele tekening), etc.)

### Zoeken naar objecten

[DeepskyLog](http://www.deepskylog.be) bevat info over bijna 40.000 deepsky objecten. Uit al die objecten kan je een selectie maken door in het linkermenu onder Overzicht op de knop **Zoek object** te klikken. Je krijgt dan een zoekformulier waarin je kan zoeken op objectnaam, sterrenbeeld, magnitude, type etc. Elk veld dat je selecteert in het formulier levert een verdere beperking van de zoekresultaten op.

> Om de resultatenlijst te beperken kan je objecten uit bepaalde catalogi met zwakkere objecten niet opnemen in de uiteindelijke resultatenlijst. Hiervoor vink je één of meer vakjes aan naast de betreffende catalogi achter het **Exclude** veld. De objecten uit die catalogus worden dan niet opgenomen in de lijst van resultaten.

Enkele voorbeelden:

#### Zoeken naar alle Messier objecten

> * Selecteer in de dropdownbox naast **Objectnaam** voor **M** en laat het catalogusnummer en de overige velden leeg.
> * Klik op de knop **Zoek objecten**

Je krijgt dan een tabel met alle Messier objecten. Andere veel voorkomende catalogi zoals NGC, Caldwell, H400, HII en IC zijn ook bovenaan in de dropdownbox geplaatst zodat deze snel terug te vinden zijn. De andere catalogi bevinden zich in alfabetische volgorde.

#### Zoeken naar alle objecten op pagina 193 van de Uranometria atlas

> * Selecteer **Uranometria** bij **Atlaspagina** en typ **193** in het vakje eronder
> * Klik op de knop **Zoek objecten**

Je krijgt dan een lijst van alle objecten op die atlaspagina.

> Het kan soms zijn dat objecten aan de rand van de pagina niet opgenomen worden in de uiteindelijke resultatenlijst omdat die zich in de overlapzone tussen 2 aangrenzende pagina's bevindt. Het object komt dan voor in de lijst van de aangrenzende pagina.

[DeepskyLog](http://www.deepskylog.be) kent de paginanummers voor de meest gebruikte astronomische atlassen:

   * Millenium Star Atlas
   * Pocket Sky Atlas
   * Sky Atlas
   * Taki Atlas
   * TriAtlas B (Torres)
   * TriAtlas BC (Torres)
   * TriAtlas C (Torres)
   * Uranometria
   * Uranometria (2de editie)

#### Zoeken naar alle bolvormige sterrenhopen in het sterrenbeeld Ophiuchus

> * Selecteer **Ophiuchus** in de dropdownbox bij **Sterrenbeeld**
> * Kies voor **Bolvormige sterrenhoop** in de dropdownbox bij **Type**
> * Klik op de knop **Zoek objecten**

Het resultaat is een lijst van alle bolvormige sterrenhopen in het sterrenbeeld Ophiuchus.

> Als er geen objecten van een bepaalde soort voorkomen in een bepaald sterrenbeeld, worden er geen resultaten getoond!

### Details van een object bekijken

De snelste manier om de details van een object te bekijken, is door de naam van het object in te typen in het invulveld onder **Overzicht** en te klikken op **Zoek object**. Indien het object gevonden wordt in de database, worden de details van het object getoond:

Naast **Gezien:** staat aangegeven hoeveel waarnemingen (indien aanwezig) er ingegeven zijn van het object.

> * **X** betekent dat je het object nog niet gezien hebt maar dat er wel waarnemingen zijn van andere gebruikers (standaard voor niet ingelogde gebruikers)
> * **Y** betekent dat je het object al gezien hebt (enkel voor ingelogde gebruikers)
> * - betekent dat het object nog niet eerder waargenomen werd

Tussen haakjes wordt het aantal waarnemingen van het object en voor ingelogde gebruikers, indien aanwezig, na de schuine streep, het aantal waarnemingen dat jij al hebt ingegeven van dit object gevolgd door de meest recente datum waarop je dit object waargenomen hebt. Enkele voorbeelden:

> * **X(30)**: betekent dat het object reeds 30 maal werd waargenomen maar dat je het object zelf nog niet gezien hebt (of dat je niet ingelogd bent als geregistreerde gebruiker)
> * **Y(30/3) 20070713**: betekent dat er 30 waarnemingen zijn van het object en dat je het object zelf al 3 keer hebt waargenomen, de laatste keer op 13 juli 2007

> Indien je een standaard instrument en standaard waarneemplaats met grensmagnitude of SQM hebt ingegeven, wordt ook de contrastreserve en optimale vergroting voor het object weergegeven bij de details van het object (enkel voor geregistreerde gebruikers). Zie verderop in deze handleiding voor meer info over grensmagnitude, contrastreserve en optimale vergroting.

Linksbovenaan, onder de naam van het object, kan je op **Interactieve atlas** klikken. Hiermee wordt er een interactieve atlas getoond, gecentreerd op het object. Deze atlas is gebaseerd op de gegevens van alle waarnemingen in DeepskyLog en duidt oa aan welke objecten reeds waargenomen zijn etc. Meer info verkrijg je door '**h**' (Help) te drukken op de atlaspagina. Met de letter '**p**' (Print), wordt er een PDF-document gemaakt van het getoonde atlasbeeldveld. Deze file kan je gemakkelijk bewaren en afdrukken als zoekkaartje.

Onderaan de tabel staat er (indien aanwezig) ook een NGC beschrijving waarbij gebruik gemaakt wordt van [Dreyer Codes](https://github.com/DeepskyLog/DeepskyLog/wiki/Dreyer-beschrijvingen). Hiermee kan je je snel een beeld vormen van de visuele impressie van het object.

Door op de getallen na **Bekijk DSS beeld** te klikken, krijg je een beeldje van de STScI Digitized Sky Survey gecentreerd op de coordinaten van het deepsky object. De grootte van het beeldveld is instelbaar op 15'x15', 30'x30' of 60'x60'.

Rechtsbovenaan kan je ook op **Deepskylog kaart (pdf): Overzicht, Zoeken of Detail** klikken. Hiermee wordt er automatisch een kaartje in PDF formaat gemaakt, gecentreerd op het object. De grootte van het beeldveld varieert tussen 6x4, 3x2 en 0.7x0.5 graden, afhankelijk van de gekozen optie.

bq. Voor de twee eerste opties (overzichtskaart en zoekkaart), worden er geen objecten opgenomen uit de UGC, CGCG, etc catalogi. Indien je deze objecten toch wil tonen op het gegenereerde PDF-kaartje, kan je beter via de interactieve atlas werken en daar de gewenste objecten tonen. Als je dan op 'p' drukt, worden alle objecten die op het beeldscherm staan, ook opgenomen in het PDF-document.

Helemaal onderaan de details van het object, krijg je in tabelvorm een overzicht van alle **nabijgelegen objecten** (nabijheid instelbaar met de dropdown box van 5 boogminuten tot 3 graden rond het object). Het object zelf wordt ook opgenomen in deze lijst en wordt aangeduid met een donkerder achtergrond.

### Overzicht van alle actieve waarnemers in Deepskylog

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/observers.gif)

Je kan eenvoudig een overzicht krijgen van alle actieve waarnemers in DeepskyLog door in het linkermenu onder Overzicht op **Waarnemers** te klikken. Je krijgt dan een tabel die standaard omgekeerd gesorteerd is op het totaal aantal ingegeven waarnemingen van alle waarnemers in DeepskyLog. Je kan door op de respectievelijke kolomnaam te klikken sorteren op:

   * waarnemer
   * aantal waarnemingen in totaal
   * aantal waarnemingen van het laatste jaar (1 jaar teruggerekend vanaf de huidige datum)
   * aantal waargenomen objecten uit een bepaalde catalogus (via de dropdown box bovenaan de kolom)
   * aantal verschillende objecten waargenomen door de verschillende waarnemers

> De percentages tussen haakjes verwijzen telkens naar de verhouding tussen het ervoor weergegeven aantal en het totaal aantal van de bijhorende kolom.

Met de pijltjes boven- en onderaan de tabel kan je snel door de verschillende pagina's van de tabel scrollen. Je kan naar een specifieke pagina gaan door het paginanummer in het invoerveld tussen de pijltjes in te vullen en op enter te drukken.

In het overzicht van de waarnemers wordt standaard het totaal aantal waargenomen Messierobjecten opgenomen in het overzicht. Door in de dropdownbox een andere catalogus te kiezen, kan je eenvoudig een rangschikking maken van enkel die waarnemers die objecten uit een bepaalde catalogus waargenomen hebben, omgekeerd gesorteerd op het aantal waargenomen objecten uit die catalogus.

> Wil je bv. weten wat de ranglijst is qua H400 (Herschel 400) objecten, selecteer je deze catalogus in de dropdown en wordt in de tabel enkel die waarnemers getoond die reeds H400 objecten hebben waargenomen. Klik je op een getal in deze kolom, dan krijg je een overzicht van alle objecten uit die catalogus waargenomen door die bepaalde waarnemer (in het groen) of nog niet waargenomen door die waarnemer (in het rood). Klikken op een groen vakje leid je naar alle waarnemingen van dat object door die waarnemer, klikken op een rood vakje naar de details van het nog niet waargenomen object.
>
> ![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/observed_h400.jpg)
>
> Geregistreerde gebruikers kunnen tevens bekijken hoeveel objecten bepaalde waarnemers uit een bepaalde waarneemlijst waargenomen hebben door onderaan in de dropdownbox boven de kolom, de waarneemlijst te selecteren! Voor meer details over waarneemlijsten, zie verderop in de handleiding bij de functies voor geregistreerde gebruikers.

### Details van een waarnemer

Wil je meer info over een bepaalde waarnemer, dan kan je eender waar in Deepskylog op zijn naam klikken en krijg je een foto van de waarnemer, zijn gebruikte instrument en waarneemplaats (indien hij deze info heeft toegevoegd aan zijn profiel) samen met een overzicht van het totale aantal (verschillende) waargenomen objecten (ten opzichte van het totale aantal waargenomen objecten door alle waarnemers). Dit wordt tevens weergegeven voor de kometenmodule (voor zover van toepassing). De percentages verwijzen naar de verhouding tussen de cijfers ervoor.

Daarnaast worden het totale aantal waargenomen Messier-, Caldwell-, H400- en H II-objecten ten opzichte van het totale aantal aanwezige objecten uit de catalogus getoond. Helemaal onderaan wordt de rang in de lijst van waarnemers weergegeven (tevens voor de kometenmodule).

### Overzicht van de meest populaire objecten in Deepskylog

Selecteer in het linkermenu onder Overzicht voor **Populaire objecten** en je krijgt een overzicht van de meest bekeken objecten in DeepskyLog.

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/popular_objects_not_logged_in.gif)

Dit overzicht is handig om snel een idee te krijgen van de meest interessante en/of gemakkelijkste objecten aan de hemel. Let op, deze lijst is dynamisch opgebouwd op basis van alle waarnemingen in DeepskyLog. Daardoor is de lijst natuurlijk onderhevig aan de seizoenen en zo spreekt het voor zich dat M 42 (de Orionnevel) hoger scoort in deze lijst in de wintermaanden omdat dit object dan wel zichtbaar is in tegenstelling tot bv. M 57 (de Ringnevel), die weer beter zal scoren tijdens de zomermaanden.

Net zoals voor andere tabellen kan je ook hier sorteren door gebruik te maken van de pijltjes links en rechts van de kolomnamen. Scrollen door de verschillende pagina's van de tabel kan door de pijltjes rechtsboven de tabel te gebruiken of het paginanummer van de tabel in te vullen in het vakje tussen de pijltjes en op enter te drukken.

Geregistreerde en ingelogde waarnemers krijgen, indien ze een typische grensmagnitude of SQM voor hun standaard waarnemingsplaats en een standaard instrument ingegeven hebben, bij de lijst van populaire objecten de contrastreserve (met kleuraanduiding) en een aanbevolen vergroting (uit hun ingegeven oculairen) te zien. Daarnaast krijgen ze te zien hoeveel keer het object reeds werd waargenomen (gevolgd door het aantal keer dat ze zelf het object hebben waargenomen) en indien aanwezig, wanneer ze zelf het object de laatste keer hebben waargenomen. Indien ingelogde gebruikers een standaard atlas hebben opgegeven, krijgen ze tevens het paginanummer van hun standaardatlas bij elk object te zien.

![](https://github.com/DeepskyLog/Documents/blob/master/Images/Wiki/Handleiding/popular_objects.gif)

### Aanmaken van een Deepskylog account

Voor het invoeren van eigen deepsky- en kometenwaarnemingen in de database, is een [DeepskyLog](http://www.deepskylog.be) account vereist. Dit is overigens volledig gratis.

> 1. Klik in het linkermenu boven de inlogbox op *Registreer*
> 1. Kies een *gebruikersnaam* en *paswoord* en vul de overige velden in
> 1. Klik op de knop *Registreer*

> Je registratie wordt gecontroleerd door de beheerders van [DeepskyLog](http://www.deepskylog.be) om eventuele misbruiken van de service te vermijden. Dit dient manueel te gebeuren en daarom kan het een tijdje duren vooraleer je account goedgekeurd wordt. Na goedkeuring, krijg je een email op het door jouw opgegeven emailadres en kan je inloggen op DeepskyLog.

## Functies voor geregistreerde gebruikers

### Inloggen in Deepskylog

Eenmaal je DeepskyLog account is goedgekeurd, kan je inloggen met de door jou gekozen gebruikersnaam en paswoord. Hiervoor moet je op de hoofdpagina bovenaan in het linkermenu je **gebruikersnaam** en **paswoord** invullen onder **Log in** en bevestigen door **Enter** te drukken.

> Je gebruikersnaam en paswoord zijn hoofdlettergevoelig!!!

> Om gebruik te maken van DeepskyLog moet je in je browser wel cookies toelaten van www.deepskylog.be! De cookies zijn onschuldig en brengen geen schade aan je systeem toe.

Na succesvol inloggen, kom je automatisch op het overzicht van de ingevoerde waarnemingen van het laatste jaar terecht.

### Persoonlijke data wijzigen

> Geregistreerde gebruikers doen er goed aan om snel nadat hun account goedgekeurd werd, hun persoonlijke data te wijzigen. Het correct instellen van je persoonlijke data, zoals het opgeven van je standaard instrument, standaard waarneemplaats en gebruikte oculairen vereenvoudigt het ingeven van waarnemingen enorm! Tevens laat dit je toe om enkel bv. Nederlandstalige waarnemingen te zien of om bij het overzicht van objecten, enkel het paginanummer van de door jou gebruikte atlas te laten zien.

Om je persoonlijke data te wijzigen, kies je in het linkermenu in de dropdown box onder **Toevoegen/Wijzigen** voor **Persoonlijke data**. In het invulformulier kan je je emailadres, paswoord, naam en voornaam wijzigen (bv. schrijffouten bij de registratie). Tevens kan je aanvinken of je waarnemingen wil invoeren/bekijken in lokale tijd en kan je je ICQ waarnemercode invoeren voor komeetwaarnemingen.

Met behulp van de dropdownboxen kan je je standaard waarneemplaats, instrument en atlas aangeven. Hiermee vergemakkelijk je het ingeven van nieuwe waarnemingen doordat je instrument en waarneemplaats reeds ingevuld zijn in het waarneemformulier. Door het opgeven van een **standaard atlas** wordt bij alle objecten in DeepskyLog standaard het atlasnummer getoond van de door jou gebruikte atlas.

Met de dropdown box voor de **standaard taal**, kan je de interface van Deepskylog tonen in de door jou gekozen taal. Met de dropdown box voor **standaard taal waarnemingen**, worden al je nieuw ingevoerde waarnemingen aangevinkt als zijnde beschreven in de opgegeven taal. Met behulp van de aanvinkvakjes kan je aangeven van welke talen je waarnemingen wil zien in DeepskyLog.

Tevens is het nuttig voor andere waarnemers om een foto van jezelf op te laden. Hiermee krijgen andere waarnemers een idee van hoe jij en/of je instrument eruit ziet zodat de waarnemingen een persoonlijker tintje krijgen. Dit kan je doen door naast het **Foto** veld op de knop **Bladeren...** te klikken en een jpg-fotobestand te selecteren.

> Om de wijzigingen aan je profiel op te slaan, moet je je paswoord vooraf een tweede maal bevestigen en daarna op **Pas aan** klikken!

### Copyright melding

Indien je automatisch een copyright melding wil toevoegen aan al je waarnemingen en tekeningen, kan je bij Persoonlijke data, een copyright melding invullen in het betreffende tekstvak. Indien je hier niets invult, wordt er standaard niets vermeld bij je waarnemingen (zie ook terms of use).

### Wijzigen paswoord

Om je paswoord te wijzigen, ga je in het linkermenu in de dropdown box onder **Toevoegen/Wijzigen** voor **Persoonlijke data**. In het invulformulier verander je je paswoord (gemaskeerd door sterretjes) en bevestig je dit in het vakje eronder. Klik daarna op *Pas aan*.

> Je paswoord is hoofdlettergevoelig!

### Paswoord vergeten

Indien je je paswoord echt niet meer weet, kan je altijd een mailtje sturen naar developers@deepskylog.be om een nieuw paswoord aan te vragen. Het is niet mogelijk om je oude paswoord op te sturen aangezien dit geencrypteerd (en dus onleesbaar) bijgehouden wordt in de DeepskyLog database.

### Waarneemplaatsen

#### Nieuwe waarneemplaats toevoegen

Indien je een waarneming wil toevoegen vanop een nog niet eerder ingegeven waarneemplaats, moet je deze waarneemplaats eerst toevoegen vooraleer je die waarneming kan invoeren. Dit doe je door bovenaan het scherm boven de derde dropdown box naast **Locatie** op **Beheer** te klikken of bij het invoerformulier bij **Nieuwe waarneming** voor **Nieuwe plaats** te kiezen.

Je hebt nu drie mogelijkheden om de gegevens van een waarneemplaats in te geven:

> 1. Onder het overzicht van waarneemplaatsen kies je er voor om met behulp van de dropdownbox een reeds door andere waarnemers in de DeepskyLog database ingegeven waarneemplaats te selecteren. De gegevens worden automatisch ingevuld in het formulier.
> 1. Je klikt op **Zoek een locatie uit de database** en zoekt zo de coördinaten op (voorlopig enkel beschikbaar voor Belgie, Frankrijk, Duitsland en Nederland). Door op de naam van de gevonden plaats te klikken, worden de details ervan automatisch ingevuld in het formulier.
> 1. Je voert de gegevens van de waarneemplaats manueel in het formulier in.

Controleer de gegevens van de waarneemplaats en bevestig met **Voeg locatie toe**

#### Standaard waarneemplaats instellen

Indien je een standaard waarneemplaats met bijhorende typische grensmagnitude of SQM (Sky Quality Meter) waarde hebt ingegeven, laat dit samen met je standaard instrument toe om de **contrastreserve** van objecten te bepalen. Tevens wordt bij het ingeven van nieuwe waarnemingen automatisch je standaard waarneemplaats geselecteerd als vaste waarneemplaats zodat het ingeven van nieuwe waarnemingen in de toekomst sneller verloopt.

Een standaard waarneemplaats instellen kan op verschillende manieren (in volgorde van moeilijkheid):

> 1. Selecteer in de derde dropdown box bovenaan onder **Locatie** voor je standaard waarneemplaats. Je standaard waarneemplaats is meteen aangepast in je persoonlijke profiel (en eventueel bijbehorende contrastreserves voor deepsky objecten).
> 1. Selecteer boven de derde dropdown box bovenaan naast **Locatie** voor **Beheer**. Je krijgt dan een overzicht van al jouw waarneemplaatsen. In de laatste kolom kan je dan door middel van radio buttons aangeven wat je standaard locatie wordt.
> 1. Onder **Toevoegen/Wijzigen** in het linkermenu kies je in de dropdown box voor **Persoonlijke data**. In de **Standaard waarneemplaats** dropdown box in het formulier selecteer je dan je standaard waarnemingsplaats. Typ en bevestig je paswoord en klik op **Pas aan**. Je standaard waarneemplaats is aangepast in je persoonlijk profiel.


> Bij de bovenstaande manieren wordt de lijst van waarneemplaatsen in de dropdown box beperkt tot jouw persoonlijke waarneemplaatsen, overige waarneemplaatsen in de DeepskyLog database worden niet opgenomen in deze lijst! Wanneer je een eerste waarneming doet vanop een nieuwe locatie, wordt deze automatisch opgenomen in de lijst van jouw waarneemplaatsen.

#### Wijzigen van de grensmagnitude / SQM (of andere data) van een waarneemplaats

Indien je bij het toevoegen van een waarneemplaats de typische grensmagnitude of SQM waarde nog niet hebt toegevoegd of indien je deze achteraf wil wijzigen, kan je dit doen door:

> * Selecteer boven de derde dropdown box bovenaan naast **Locatie** voor **Beheer**
> * Je krijgt een tabel met een overzicht van al jouw waarneemplaatsen
> * **Klik op de naam van de waarneemplaats** waarvan je de gegevens wil wijzigen
> * Verander de gegevens in het invulformulier en bevestig met **Wijzig locatie**

Op eenzelfde manier kan je de andere gegevens over je waarneemplaats wijzigen.

> De ingevoerde gegevens gelden alleen voor jouw waarneemplaatsen! Zo kan het bv. zijn dat er nog iemand vanop dezelfde plaats waarneemt, maar een andere grensmagnitude of iets andere coördinaten opgeeft. Dit heeft geen invloed op de door jou ingevoerde gegevens of omgekeerd: waarneemplaatsen zijn namelijk persoonlijk voor iedere waarnemer afzonderlijk.

Het bepalen van de grensmagnitude kan met behulp van een stertest. Het bepalen van de SQM waarde kan met behulp van een sky quality meter, die je een exacte waarde geeft over de helderheid van de hemelachtergrond.

#### Verwijderen van een waarneemplaats

> Het verwijderen van een waarneemplaats is enkel mogelijk indien er door jou nog geen waarnemingen verricht zijn vanop deze waarneemplaats!

Om een waarneemplaats te verwijderen, doe je:

> * Selecteer boven de derde dropdown box bovenaan naast **Locatie** voor **Beheer**
> * Je krijgt een tabel met een overzicht van al jouw waarneemplaatsen
> * In de lijst met waarneemplaatsen, klik je achter de waarneemplaats die je wil verwijderen op **verwijder**
> * De waarneemplaats werd verwijderd uit je lijst met waarneemplaatsen

> Waarneemplaatsen zijn specifiek voor een bepaalde waarnemer. Het verwijderen van een waarneemplaats heeft dus geen gevolgen voor andere waarnemers.

In het overzicht van waarneemplaatsen, staat achteraan elke waarneemplaats aangeduid hoeveel waarnemingen je al verricht hebt vanop deze waarneemplaats. Als je hierop klikt, krijg je een lijst van alle waarnemingen die je vanaf die plaats al hebt uitgevoerd.

### Instrumenten

#### Nieuw instrument toevoegen

Vooraleer je een waarneming kan toevoegen in DeepskyLog, moet het instrument waarmee je de waarneming gedaan hebt, aanwezig zijn in je persoonlijke lijst met instrumenten. Kies bovenaan boven de tweede dropdown box naast **Instrument** voor **Beheer**. Hierna heb je twee mogelijkheden:

> 1. Onder het overzicht van instrumenten selecteer je in de dropdownbox een reeds bestaand instrument uit de volledige DeepskyLog database. Na selectie, worden de gegevens van het instrument in het onderliggende formulier ingevuld.
> 1. Voer de gegevens van je instrument manueel in het formulier in.

Bevestig de gegevens van het instrument met de knop **Voeg instrument toe**. Het instrument wordt toegevoegd aan de lijst van jouw instrumenten.

#### Standaard instrument instellen

Indien je een standaard instrument hebt ingegeven, laat dit samen met de opgegeven grensmagnitude of SQM waarde van je standaard waarneemplaats toe om automatisch de contrastreserve van objecten te bepalen. Tevens wordt bij het ingeven van nieuwe waarnemingen automatisch je standaard instrument geselecteerd als het instrument waarmee je de waarneming uitgevoerd hebt, zodat het ingeven van opeenvolgende waarnemingen veel sneller verloopt.

Een standaard instrument instellen kan op verschillende manieren (in volgorde van moeilijkheid):

> 1. Selecteer in de tweede dropdown box bovenaan onder **Instrument** voor je standaard instrument. Je standaard instrument is meteen aangepast in je persoonlijke profiel (en eventueel bijbehorende contrastreserves voor deepsky objecten).
> 1. Selecteer boven de tweede dropdown box bovenaan naast **Instrument** voor **Beheer**. Je krijgt dan een overzicht van al jouw instrumenten. In de laatste kolom kan je dan door middel van radio buttons aangeven wat je standaard instrument wordt.
> 1. Onder **Toevoegen / Wijzigen** in het linkermenu kies je in de dropdown box voor **Persoonlijke data**. In de **Standaard instrument** dropdown box in het formulier selecteer je dan je standaard instrument. Typ en bevestig je paswoord en klik op **Pas aan**. Je standaard instrument is aangepast in je persoonlijk profiel.

Bij bovenstaande manieren wordt de lijst van instrumenten in de dropdown box beperkt tot jouw instrumenten. Overige instrumenten in de DeepskyLog database worden niet opgenomen in deze lijst! Wanneer je een eerste waarneming doet met een bepaald instrument, wordt dit automatisch opgenomen in jouw lijst van instrumenten.

#### Wijzigen van een instrument

Indien je de details van een instrument achteraf wil wijzigen, kan je dit doen door:

> * Selecteer boven de tweede dropdown box bovenaan naast **Instrument** voor **Beheer**
> * Je krijgt een tabel met een overzicht van al jouw instrumenten
> * In de lijst met instrumenten, klik je op de **naam van het instrument** waarvan je de gegevens wil wijzigen
> * Pas de gegevens in het formulier aan en klik op **Wijzig instrument**

> De ingevoerde gegevens gelden alleen voor jouw instrumenten! Zo kan het bv. zijn dat er nog iemand met hetzelfde instrument waarneemt, maar iets andere details opgeeft. Dit heeft geen invloed op de door jou ingevoerde instumentgegevens of omgekeerd. Instrumenten zijn namelijk persoonlijk voor iedere waarnemer afzonderlijk.

#### Verwijderen van een instrument

> Het verwijderen van een instrument is enkel mogelijk indien er door jou nog geen waarnemingen verricht zijn met dit instrument!

Om een instrument te verwijderen, doe je:

> 1. Selecteer boven de tweede dropdown box bovenaan naast **Instrument** voor **Beheer**
> 1. Je krijgt een tabel met een overzicht van al jouw instrumenten
> 1. In de lijst met instrumenten, klik je achter het instrument dat je wil verwijderen op **verwijder**
> 1. Het instrument werd verwijderd uit je lijst met instrumenten

Instrumenten zijn specifiek voor een bepaalde waarnemer. Het verwijderen van een instrument heeft dus geen gevolgen voor andere waarnemers.

In de lijst van instrumenten staat achter elk instrument het aantal waarnemingen dat je met dat instrument uitgevoerd hebt. Als je hierop klikt, krijg je een lijst van alle waarnemingen die jij met dat instrument uitgevoerd hebt.

### Oculairs

Geregistreerde gebruikers kunnen in DeepskyLog een lijst bijhouden van al hun oculairs. Hierdoor kan je bij het toevoegen van een nieuwe waarneming, aangeven met welk oculair de waarneming uitgevoerd werd. Tevens laat dit toe om automatisch een optimale detectievergroting te berekenen voor deepskyobjecten aan de hand van jouw oculairs.

#### Nieuw oculair toevoegen

Voor het toevoegen van een nieuw oculair, selecteer je in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Oculairs**. Je krijgt dan een overzicht van de door jou reeds ingegeven oculairs. Het toevoegen van een nieuw oculair kan op 2 manieren gebeuren:

> 1. Kies een nieuw oculair uit de dropdown box met de reeds door andere waarnemers ingevoerde oculairs (oplopend gesorteerd op brandpuntsafstand). De details van het geselecteerde oculair worden in het formulier ingevuld. Met de knop **Voeg oculair toe** wordt dit toegevoegd aan jouw lijst met oculairs.
> 1. Voer de details van het oculair rechtstreeks in het formulier in en klik op **Voeg oculair toe** om het oculair toe te voegen aan jouw lijst met oculairs.

#### Oculair wijzigen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Oculairs**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven oculairs
> 1. Klik op de naam van het oculair waarvan je de gegevens wil wijzigen
> 1. Wijzig de gegevens in het formulier en klik op **Wijzig oculair**

#### Oculair verwijderen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Oculairs**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven oculairs
> 1. Klik op **verwijder** achteraan de lijn van het oculair dat je wil verwijderen

> Je kan enkel oculairs verwijderen waarmee je nog geen waarnemingen ingevoerd hebt! Indien je oculairs verwijdert, heeft dit geen invloed op de oculairs van andere waarnemers aangezien oculairs persoonlijk zijn voor iedere waarnemer afzonderlijk!

> In het overzicht van alle oculairs, staat er achter elk oculair vermeld hoeveel waarnemingen je reeds met dat oculair uitgevoerd hebt. Klik je op het aantal waarnemingen, dan krijg je een lijst van alle waarnemingen die je reeds met dat oculair hebt uitgevoerd.

### Filters

Geregistreerde gebruikers kunnen in DeepskyLog een lijst bijhouden van al hun filters. Hierdoor kan je bij het toevoegen van een waarneming aangeven met welke filter de waarneming uitgevoerd werd (indien van toepassing).

#### Nieuwe filter toevoegen

Voor het toevoegen van een nieuwe filter, selecteer je in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Filters**. Je krijgt dan een overzicht van de door jou reeds ingegeven filters. Het toevoegen van een nieuwe filter kan op 2 manieren gebeuren:

> 1. Kies een nieuwe filter uit de dropdown box met de reeds door andere waarnemers ingevoerde filters. De details van de geselecteerde filter worden in het formulier ingevuld. Met de knop **Voeg filter toe** wordt dit toegevoegd aan je lijst met filters.
> 1. Voer de details van de filter rechtstreeks in het formulier in en klik op **Voeg filter toe** om de filter toe te voegen aan je lijst met filters.

#### Filter wijzigen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Filters**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven filters
> 1. Klik op de naam van de filter waarvan je de gegevens wil wijzigen
> 1. Wijzig de gegevens in het formulier en klik op **Verander filter**

#### Filter verwijderen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Filters**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven filters
> 1. Klik op **verwijder** achteraan de lijn van de filter die je wil verwijderen

> Je kan enkel filters verwijderen waarmee je nog geen waarnemingen ingevoerd hebt! Indien je filters verwijdert, heeft dit geen invloed op de filters van andere waarnemers aangezien filters persoonlijk zijn voor iedere waarnemer afzonderlijk!

> In het overzicht van alle filters, staat achter elke filter aangeduid hoeveel waarnemingen je reeds gedaan hebt met die filter. Als je hierop klikt, krijg je een lijst van al jouw waarnemingen met die filter.

### Lenzen

Geregistreerde gebruikers kunnen in DeepskyLog een lijst bijhouden van al hun lenzen. Hierdoor kan je bij het toevoegen van een waarneming aangeven met welke lens de waarneming uitgevoerd werd (indien van toepassing).

#### Nieuwe lens toevoegen

Voor het toevoegen van een nieuwe lens, selecteer je in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Lenzen**. Je krijgt dan een overzicht van de door jou reeds ingegeven lenzen. Het toevoegen van een nieuwe lens kan op 2 manieren gebeuren:

> 1. Kies een nieuwe lens uit de dropdown box met de reeds door andere waarnemers ingevoerde lenzen. De details van de geselecteerde lens worden in het formulier ingevuld. Met de knop **Voeg lens toe** wordt dit toegevoegd aan je lijst met lenzen.
> 1. Voer de details van de lens rechtstreeks in het formulier in en klik op **Voeg lens toe** om de lens toe te voegen aan je lijst met lenzen.

#### Lens wijzigen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Lenzen**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven lenzen
> 1. Klik op de naam van de lens waarvan je de gegevens wil wijzigen
> 1. Wijzig de gegevens in het formulier en klik op **Verander lens**

#### Lens verwijderen

> 1. Selecteer in de dropdownbox in het linkermenu onder **Toevoegen / Wijzigen** voor **Lenzen**
> 1. Je krijgt dan een overzicht van de door jou reeds ingegeven lenzen
> 1. Klik op **verwijder** achteraan de lijn van de lens die je wil verwijderen

> Je kan enkel lenzen verwijderen waarmee je nog geen waarnemingen ingevoerd hebt! Indien je lenzen verwijdert, heeft dit geen invloed op de lenzen van andere waarnemers aangezien lenzen persoonlijk zijn voor iedere waarnemer afzonderlijk!

> In het overzicht van alle lenzen, staat achter elke lens aangeduid hoeveel waarnemingen je reeds gedaan hebt met die lens. Als je hierop klikt, krijg je een lijst van al jouw waarnemingen met die lens.

### Waarnemingen

#### Toevoegen van een nieuwe waarneming

Als je een nieuwe waarneming wil toevoegen in DeepskyLog, moet je eerst over een account beschikken op http://www.deepskylog.be. Alleen geregistreerde waarnemers kunnen deepsky- en kometenwaarnemingen toevoegen! Toevoegen van een waarneming kan op 2 manieren:

> * Typ de volledige naam van het object (bv **M 3**) in het invulveld onder **Zoeken** en klik op de knop **Nieuwe waarneming**

of

> * Klik in het linkermenu onder **Zoeken** op de knop **Nieuwe waarneming** zonder het invulveld erboven in te vullen
> * Selecteer de catalogus (bv M voor Messier) in de dropdownbox en typ het catalogusnummer (bv 3) in na **Objectnaam** en klik op **Zoek object**

In beide gevallen krijg je een formulier met bovenaan een invulformulier met de waarneming en onderaan de gegevens van het geselecteerde object ter controle. Vul ten minste alle verplichte gegevens in (gekleurde velden aangeduid met een sterretje), aangevuld met eventueel extra gegevens over de waarneming. Voor het vereenvoudigd invoeren van de **datum** kan je op datum klikken, waarbij er een popup kalender verschijnt waarbij je doorheen de verschillende maanden kan zoeken naar de waarneemdatum. Als je op een bepaalde dag klikt, wordt deze dag automatisch ingevuld in het waarneemformulier.


> Indien de waarnemingsplaats, het gebruikte instrument, oculair, filter en/of lens nog niet bestaan in de database, klik je op de oranje link waarnemingsplaats, instrument, oculair, filter of lensom dit toe te voegen in de database vooraleer je verder gaat met de overige gegevens van de waarneming toe te voegen.

De **zichtbaarheid** geeft aan hoe gemakkelijk het deepsky object waarneembaar is en varieert tussen:

   * Zeer eenvoudig, helder object
   * Object eenvoudig te zien bij direct kijken
   * Object zichtbaar bij direct kijken
   * Perifeer kijken nodig om object te zien
   * Object amper zichtbaar bij perifeer kijken
   * Zichtbaarheid van object is twijfelachtig
   * Object niet zichtbaar

> Indien je het object aanduidt als 'niet zichtbaar' wordt de waarneming wel opgenomen in de database van DeepskyLog maar wordt dit object niet afgevinkt als 'gezien' in de lijst van waarnemingen van dat object of de lijst van waarnemers van DeepskyLog.

De **seeing** is een maat voor de atmosferische turbulentie en wordt meestal uitgedrukt met behulp van de Pickering Seeing Scale (1-10). Om de waarneming te vergemakkelijken, gebruikt DeepskyLog een beschrijving gaande van (tussen haakjes de overeenkomstige Pickering waarde):

   * Slecht (1-2)
   * Zwak (3-4)
   * Middelmatig (5-6)
   * Goed (7-8)
   * Uitstekend (9-10)

Je kan met behulp van radio buttons en een checkbox aanduiden of het waargenomen object stellair, uitgestrekt is of structuur heeft.

Met behulp van checkboxen kan je voor bolvormige sterrenhopen en open sterrenhopen daarenboven aanduiden of de cluster opgelost is (in sterren), gedeeltelijk onopgelost is (in sterren), een ongebruikelijke vorm heeft of kleurcontrast bezit.

Voor open sterrenhopen kan je daarenboven nog het **clustertype** aanduiden tussen klasse A en klasse J ([Cluster Types](https://github.com/DeepskyLog/DeepskyLog/wiki/Open-Cluster-types)).

Je kan ook een tekening toevoegen door op **Bladeren...** te klikken naast het veldje **Tekening** en dan je tekening te selecteren door het juiste bestand op te zoeken op je schijf.

> DeepskyLog is voorlopig alleen bedoeld voor visuele deepsky waarnemingen, daarom is het niet toegelaten om foto's van deepsky objecten toe te voegen! Schetsen en tekeningen die met een digitaal programma gemaakt werden, zijn natuurlijk wel toegelaten.

Onder **Hulp bij het beschrijven** krijg je alvast enkele tips om een zo zinvol mogelijke waarneming van een deepskyobject te maken.

De taal van de beschrijving kan geselecteerd worden in de dropdownbox onder de beschrijving. Hierdoor kunnen andere waarnemers snel selecteren op waarnemingen in hun eigen taal. Standaard staat dit veld op de taal die je geselecteerd hebt als je standaard taal voor het invoeren van waarnemingen in je persoonlijk profiel. Zie hogerop in deze handleiding hoe je dit kan wijzigen.


> Als je in je beschrijving M 5 schrijft of NGC 891, dan wordt er automatisch een link aangemaakt naar de details van het betreffende object. Dit werkt enkel voor Messier en NGC objecten! Hierdoor kan je in je beschrijving gemakkelijk aanklikbare links genereren naar andere deepsky objecten. Opgepast, zorg er wel voor dat je niet per ongeluk links maakt naar deze objecten door bv. te schrijven: ster van m 9 in de buurt, want dan wordt er ook automatisch een link naar M 9 gelegd! Als je magnitude 9 bedoelt, schrijf dan ook mag 9 of magnitude 9 ipv m 9...

Achteraf klik je op **Voeg toe** om de waarneming toe te voegen of op **Wis velden** indien je terug opnieuw wil beginnen met het invullen van de waarneming.

#### Toevoegen van waarnemingen via een CSV file

In plaats van je waarnemingen één voor één in te voeren in DeepskyLog, kan je ook gebruik maken van een CSV (comma separated value) file. Op deze manier kan je gemakkelijk en snel meerdere waarnemingen tegelijkertijd invoeren. Hiervoor maak je in een rekenblad een tabel aan met al je waarnemingen die je wil invoeren in DeepskyLog en exporteer je dit bestand van hieruit naar CSV. Daarna importeer je dit via de knop **Nieuwe waarneming** in het linkermenu en klik je daarna op **Importeer waarnemingen vanuit CSV bestand**.

Het CSV bestand moet er als volgt uitzien:

NGC 2392;Piet Janssens;21-01-2005;20:45;Aalst;Obsession 15";31mm Nagler;Lumicon O-III filter;Televue 2x Barlow;2;4.0;3;nl;Mooie planetaire nevel met een zeer heldere centrale ster!
M 35;Piet Janssens;21-01-2005;20:53;Aalst;Obsession 15";;;;2;4.0;1;nl;Ongeveer dertig leden tellend in gebogen lijnen.
...

De seeing wordt aangegeven door een nummer tussen 1 en 5 (1=uitstekend, 2=goed, 3=middelmatig, 4=zwak, 5=slecht).

De zichtbaarheid wordt aangegeven door een nummer tussen 1 en 7 (1=Zeer eenvoudig, helder object, 2=Object eenvoudig te zien bij direct kijken, 3=Object zichtbaar bij direct kijken, 4=Perifeer kijken nodig om object te zien, 5=Object amper zichtbaar bij perifeer kijken, 6=Zichtbaarheid van object is twijfelachtig, 7=Object niet zichtbaar).

Een waarneming met het blote oog moet 'Naked Eye' als instrument bevatten.

Taal moet de korte naam van de taal zijn (nl voor Nederlands)

> De instrumenten, waarneemplaatsen, oculairs, filters en objecten in het CSV bestand moeten reeds vooraf bekend zijn in DeepskyLog. Indien dit niet het geval is, zal er een foutboodschap verschijnen en worden er geen(!) waarnemingen toegevoegd. De ontbrekende informatie moet dan manueel toegevoegd worden aan DeepskyLog totdat er geen foutboodschappen meer verschijnen.

> Indien alles goed gaat, worden de ingevoerde waarnemingen getoond in het overzicht van alle waarnemingen. Vergewis u er van dat u geen twee maal hetzelfde bestand importeert, aangezien dubbele waarnemingen achteraf één voor één manueel verwijderd moeten worden!

Alleen waarnemingen met je eigen naam (voornaam + naam voluit) zullen toegevoegd worden in DeepskyLog.

#### Wijzigen van een bestaande waarneming

Indien je een waarneming achteraf wil wijzigen, zoek je de waarneming op in de database (bv via de knop **Zoek waarnemingen** in het linkermenu)

> 1. Bekijk de details van de waarneming door op **D** te klikken op het einde van de lijn van de waarneming
> 1. Je krijgt nu alle details over de geselecteerde waarneming te zien. Helemaal onderaan, klik je op **Wijzig waarneming**.
> 1. Je krijgt nu een invulformulier te zien met daarin reeds alle details van de waarneming ingevuld. Breng de nodige wijzigingen aan en klik op **Wijzig waarneming**
> 1. De waarneming wordt gewijzigd en wordt opnieuw getoond ter controle

> Het spreekt voor zich dat je alleen maar waarnemingen van jezelf kan wijzigen! Ook de objectnaam van de waarneming kan je achteraf niet meer wijzigen. Indien de objectnaam verkeerd is, dien je eerst de waarneming volledig te verwijderen door bij details van de waarneming op **Verwijder waarneming** te klikken en daarna een nieuwe waarneming in te voegen met het correcte object!

> Het verwijderen van een waarneming is definitief!

#### Verwijderen van een waarneming

> 1. Zoek de te verwijderen waarneming op via bv. de knop **Zoek waarnemingen** in het linkermenu of door deze op te zoeken in de lijst van **Mijn waarnemingen** onder Overzicht.
> 1. Bekijk de details van de waarneming door op **D** te klikken op het einde van de lijn met de waarneming.
> 1. Onderaan de details van de waarneming, klik je op **Verwijder waarneming**

> Het verwijderen van een waarneming is definitief en kan niet ongedaan gemaakt worden! Het spreekt natuurlijk voor zich dat je enkel je eigen waarnemingen kan verwijderen...

### Nieuwe deepsky objecten toevoegen aan de database

Soms gebeurt het dat een waargenomen object niet voorkomt in de reeds aanwezige database van DeepskyLog. Je kan dan manueel het object toevoegen aan de database zodat je toch je waarneming van dat object kan loggen.

1. Selecteer in de dropdown box in het linkermenu onder **Toevoegen / Wijzigen** voor **Nieuw object**
1. Je krijgt een popup waarin de instructies vermeld staan: bij Naam vul je in het linkerveld de catalogus in, in het rechterveld vul je het nummer in. Klik daarna op **Controleer de naam**
1. Er wordt een lijst getoond van objecten waarvan de naam mogelijk overeenkomt met het object dat je probeert toe te voegen. Indien je object reeds voorkomt in de databank van DeepskyLog, kan je op de naam van het object klikken in de lijst om de details ervan te bekijken en moet je geen nieuw object meer toevoegen. Je kan ook op de knop **Annuleer toevoegen** klikken.
1. Indien je zeker bent dat de naam van het object dat je wil toevoegen, niet voorkomt in de database, kan je op **Bevestiging** klikken.
1. Daarna wordt er gevraagd om de **coördinaten** van het object in te geven.
1. Op basis van de coördinaten van het object wordt er nogmaals een lijst getoond van objecten die zich in de buurt van de coördinaten bevinden. Controleer nogmaals of het object niet voorkomt in deze lijst. Hierdoor wordt er voorkomen dat er objecten meermaals opgenomen worden in de DeepskyLog databank
1. Indien het object niet voorkomt in deze tweede lijst, kan je op **Bevestiging** klikken en de rest van de gegevens over het object toevoegen. Het sterrenbeeld is reeds ingevuld, het type is verplicht, de overige velden zijn facultatief (maar natuurlijk wel aan te raden).
1. Klik daarna op **Voeg object toe** om het object effectief toe te voegen aan de databank.

### Waarneemlijsten

Waarneemlijsten zijn een handig hulpmiddel om verschillende objecten op te nemen die je om één of andere reden gegroepeerd wenst te zien in een lijst. Als je bv. graag een lijstje van edge-on galaxies aanlegt om een volgende waarneemnacht voor te bereiden, dan kan dat via een waarneemlijst. Je kan zelf de objecten opzoeken die je aan die waarneemlijst wil toevoegen.

#### Nieuwe waarneemlijst maken

Een nieuwe waarneemlijst aanmaken doe je door:

> 1. Klik bovenaan in DeepskyLog, boven de eerste dropdownbox naast **Lijst** op **Beheer**
> 1. Typ de naam van de nieuwe lijst in het tekstveld achter **Nieuwe lijst**
> 1. Klik op *Voeg toe*

Eenmaal de waarneemlijst aangemaakt, kan je er deepsky objecten aan toevoegen.

> Een waarneemlijst is standaard privé (alleen jij kan jouw waarneemlijst zien), tenzij je tijdens het aanmaken **Publieke lijst** hebt aangevinkt. Hiermee geef je aan dat jouw lijst zichtbaar is voor alle gebruikers op www.deepskylog.be. Jij blijft wel de enige die de lijst kan aanpassen, anderen kunnen hem enkel consulteren of gebruiken bij een zoekopdracht (bv. via Zoek Object).

#### Activeren van een waarneemlijst

Om deepsky objecten toe te voegen aan een lijst, moet je de waarneemlijst eerst activeren. Activeren van een waarneemlijst doe je door bovenaan onder **Lijst**, de lijst in de eerste dropdownbox te selecteren.

> Als je net een nieuwe waarneemlijst hebt aangemaakt, is deze lijst automatisch geactiveerd.

Eenmaal geactiveerd, blijft de waarneemlijst geactiveerd tot zolang je een andere lijst selecteert in de eerste dropdownbox, of wanneer je geen enkele lijst selecteert door '--------' te kiezen in de dropdown box. Die streep heeft trouwens een tweede functie: lijsten die boven de streep staan in de dropdownbox, die zijn van jou en die kan je zelf wijzigen (ongeacht of je ze publiek hebt gemaakt of niet). Waarneemlijsten die onder de lijn verschijnen, die zijn niet van jou en die kan je niet wijzigen (ze zijn trouwens publiek, want private lijsten van anderen kan je nooit zien).

#### Toevoegen van objecten aan een waarneemlijst

Eenmaal een van jouw lijsten geactiveerd is, zal je op verschillende plaatsen in de tweede kolom van de tabellen (van waarnemingen of objecten) een nieuw teken zien verschijnen: een L, een E of een R:

> **L**: het object wordt toegevoegd aan de **actieve** waarneemlijst (met zijn eventuele NGC-beschrijving)
> 
> **E**: het object wordt toegevoegd aan de **actieve** waarneemlijst met de beschrijving van die specifieke waarneming
> 
> **R**: het object wordt verwijderd uit de **actieve** waarneemlijst

Een voorbeeld:

> Als je in het linkermenu onder **Overzicht** voor bv. **Jaarwaarnemingen** kiest, dan kan je via de **Compact** keuze bovenaan, de verslagen van de waarnemingen een voor een overlopen. Veronderstel ook dat je een lijst 'ToDo' hebt opgemaakt en dat deze geactiveerd is (door deze te selecteren in de eerste dropdownbox onder Lijst), waarin je een aantal objecten wil zetten die je op vakantie de komende maand zou willen gaan bekijken. Wel je overloopt nu de waarnemingen van wat iemand deze nacht gezien heeft, en plots zie je een leuke waarneming van een object dat je nog niet hebt gezien (je kan dit afleiden uit het feit dat de voorlaatste kolom D AO (Alle observaties) zegt, en er geen MO LO (Mijn observaties / Mijn laatste observatie) bijstaat. Ok, die waarneming lijkt je leuk, en je neemt je voor dat object ook eens te bekijken.
> 
> * Klik op de **L** in de tweede kolom van het object, en dit object wordt automatisch toegevoegd aan jouw lijst (die op dat moment actief is, nl. ToDo) samen met de eventuele NGC-beschrijving van het object.
> Indien je niet alleen de standaard NGC-beschrijving wil opnemen in je waarneemlijst maar ook de beschrijving van die specifieke waarneming, dan klik je op **E**.
> * Wil je achteraf het object verwijderen uit de lijst, klik je op **R**.
>
> Je kan ook op een andere manier objecten toevoegen. Bijvoorbeeld:
>
> Nadat je de waarnemingen hebt overlopen, besluit je de Messiers die je nog niet gezien hebt in Sagittarius toe te voegen aan je lijst. Ok, dan klik je in het linkermenu onder **Overzicht** op de knop **Zoek Object**, kiest **M** (essier) in de dropdownbox achter **Objectnaam**, je kiest **Sagittarius** in de dropdownbox van **Sterrenbeeld**, je kiest bovenaan bij **Waargenomen** voor **Enkel objecten die ik nog niet waargenomen heb**, en je lanceert de query met **Zoek objecten**.
>
> Ook hier kan je weer object per object toevoegen met de **L** in de tweede kolom van de lijst. Bovenaan rechts in de tabel in de laatste kolom zie je nu ook de letter **P**, waarmee je de hele resultatenpagina ineens toevoegt aan de actieve lijst.
>
> Nog makkelijker is de optie **Alle resultaten toevoegen aan lijst**, bovenaan of onderaan de pagina. Hiermee voeg je alle objecten uit de resultatenlijst (niet enkel van die specifieke pagina) toe aan de actieve lijst.


#### Toevoegen van objecten aan een waarneemlijst via een CSV-bestand

Een laatste mogelijkheid om objecten toe te voegen aan een waarneemlijst, is dat je een CSV-bestand voorbereidt (via bv een rekenblad). Hierin dient minstens één kolom voor te komen, namelijk een kolom met de objectnamen (zoals die in DeepskyLog bekend zijn) die je aan de lijst wenst toe te voegen. In een (optionele) tweede kolom mag je een eventueel andere naam geven (bv. Object 1, Object 2 enz.) die als primaire naam gebruikt wordt in je uiteindelijke waarneemlijst. De verdere kolommen worden niet gebruikt. Bewaar dit bestand als CSV-bestand (Comma Seperated Value) op je computer.

Meer info over het gebruikte CSV-formaat vind je op http://www.deepskylog.be/index.php?indexAction=import_csv_list

> De objecten uit de eerste kolom van je CSV-bestand moeten onder exact dezelfde naam voorkomen in DeepskyLog. Indien je objecten die nog niet gekend zijn in DeepskyLog wil toevoegen aan je waarneemlijst, moet je deze eerst toevoegen aan de DeepskyLog databank vooraleer het CSV-bestand te uploaden.

Het importeren van de objecten uit je CSV-bestand naar jouw waarneemlijst gebeurt als volgt:

> 1. Selecteer in de eerste dropdown box bovenaan onder **Lijst**, jouw waarneemlijst waaraan je objecten wil toevoegen
> 1. Klik op **Importeer gegevens**
> 1. Je krijgt een uitleg over het CSV-formaat van het bestand
> 1. Klik op **Browse...** en zoek het CSV-bestand dat je op je computer hebt aangemaakt op
> 1. Klik op **Importeer!**

Indien alles goed gegaan is, zijn de objecten uit je CSV-bestand nu toegevoegd aan je waarneemlijst. Dubbele vermeldingen van objecten worden maar 1x toegevoegd aan je waarneemlijst. Indien er zich problemen voordoen, wordt dit in de foutboodschap vermeld. Verbeter de fouten in je CSV-bestand totdat er geen foutboodschap meer verschijnt.

#### Verplaatsen van objecten binnen een waarneemlijst

Indien je een persoonlijke lijst van objecten hebt aangemaakt, kan je de volgorde hiervan achteraf wijzigen door tijdens het beheren van de lijst (via de eerste dropdownbox) **op het volgnummer te klikken voor het object** in de lijst. Er opent zich dan een popup venstertje waarin je de nieuwe positie van het object in de lijst kan aangeven. Na bevestiging met **OK** wordt het object op de gewenste positie ingevoegd.

Indien je meerdere objecten wil verplaatsen binnen een waarneemlijst of deze objecten gesorteerd op meer dan 1 kolom wil bijhouden, kan je ook als volgt te werk gaan:

> 1. Selecteer de lijst in de eerst dropdown box bovenaan onder **Lijst**
> 1. Helemaal onderaan de lijst van objecten in je lijst, klik je op **Download csv-bestand**
> 1. Bewaar het CSV-bestand op je computer en lees het in via een rekenblad
> 1. Sorteer de objecten binnen het rekenblad volgens jouw eigen voorkeur en exporteer dit naar CSV-bestand
> 1. Maak de lijst leeg door op **Lijst leeg maken** te klikken
> 1. Klik op **importeer gegevens**
> 1. Klik op **Browse...** en selecteer het gesorteerde CSV-bestand op je computer
> 1. Klik op **Importeer!**

De waarneemlijst is nu gesorteerd zoals ze in het CSV-bestand gesorteerd is.

#### Verwijderen van objecten in een waarneemlijst

Om objecten in je waarneemlijst te verwijderen doe je:

> 1. Selecteer jouw lijst in de eerste dropdownbox bovenaan onder **Lijst**
> 1. Zoek in de waarneemlijst het object dat je wil verwijderen (eventueel via de pijltjes bovenaan de tabel)
> 1. Klik achter de lijn met gegevens over het object op **R**
> 1. Het object werd uit je waarneemlijst verwijderd
> 
> Het verwijderen van een object in een waarneemlijst is definitief en kan niet ongedaan gemaakt worden achteraf!

Indien je lijst actief is (de lijst staat geselecteerd in de eerste dropdown box onder Lijst), kan je eender waar in lijsten van objecten of waarnemingen, het object ook verwijderen uit je waarneemlijst door op **R** te klikken in de tweede kolom van die lijn. Terug toevoegen van het object gebeurt dan zoals hierboven beschreven door op **L** of **E** te klikken in diezelfde kolom.

#### Leeg maken van een waarneemlijst

Indien je alle objecten in een waarneemlijst wil verwijderen maar de lijst zelf wil behouden, doe je:

> 1. Selecteer in de eerste dropdown box bovenaan onder **Lijst**, jouw waarneemlijst die je wil leeg maken (jouw lijsten die je publiek hebt gemaakt, worden vooraf gegaan door Public:)
> 1. Klik op **Lijst leeg maken**

> Het leeg maken van een waarneemlijst is definitief en kan niet ongedaan gemaakt worden achteraf. Indien je per ongeluk een lijst hebt leeggemaakt, moet je de objecten achteraf één voor één opnieuw invoeren!

#### Wisselen van namen in een waarneemlijst

Als je een waarneemlijst hebt gemaakt met primaire en secundaire namen van objecten, kan je eenvoudig de primaire en secundaire namen van plaats verwisselen door bovenaan de lijst op **Wissel namen** te klikken. Hierdoor wordt de primaire naam van alle objecten, de secundaire en omgekeerd. Dit is bv handig voor een lijst van Caldwell objecten waarvan je liever de NGC-nummers wil verschijnen als 
primaire naam etc.

#### Markeren van objecten die niet zichtbaar zijn vanop je waarneemplaats in de lijst

Als je een standaard waarneemplaats hebt ingevuld, kan je in de geselecteerde lijst van objecten, objecten doorstrepen die niet zichtbaar zijn vanop de waarneemplaats (i.e. die nooit boven de horizon komen voor de geselecteerde waarneemplaats). Hiervoor klik je onderaan de lijst op **Markeer:** **Waarneemplaats**. Daarna worden alle namen van objecten die nooit boven de horizon komen, doorstreept in de lijst. Indien je dit terug ongedaan wil maken, klik je nogmaals op Waarneemplaats.

#### Aanpassen van objectbeschrijvingen in een lijst

Voor persoonlijke waarneemlijsten kan je de beschrijving van elk object afzonderlijk aanpassen in je waarneemlijst. Dit is handig indien je een details pdf-bestand wil downloaden (zie verderop in deze handleiding) waarin deze beschrijvingen opgenomen worden. Hiermee kan je bijvoorbeeld aanduiden waarom je een bepaald object in je waarneemlijst hebt opgenomen, speciale details waar je moet op letten tijdens het waarnemen of beschrijvingen van andere waarnemers toevoegen etc.

De eenvoudigste manier om de beschrijving van een object in je waarneemlijst aan te passen is als volgt:

> * Selecteer de waarneemlijst bovenaan in de eerste dropdownbox onder **Lijst**
> * Klik op de **naam van het object** in de lijst waarvan je de beschrijving wil aanpassen
> * Verander de tekst in **Lijst omschrijving** (standaard staat hier de NGC-beschrijving
> * Klik bovenaan in de eerste dropdownbox naast Lijst op **Beheer** om terug te keren naar de lijst van objecten

Wanneer je tijdens het zoeken naar waarnemingen een interessante waarneming tegenkomt waarvan je de beschrijving ook wil opnemen bij het object in je waarneemlijst, dan kan je indien je waarneemlijst actief is (staat geselecteerd in de eerste dropdownbox onder Lijst), in de tweede kolom van de lijn met de waarneming op *E* klikken. Hierdoor wordt dat object samen met de beschrijving van die specifieke waarneming toegevoegd aan je waarneemlijst. Een eventuele NGC-beschrijving blijft bestaan in je waarneemlijst. Je kan de beschrijving van het object achteraf natuurlijk nog wijzigen op hierboven beschreven manier.

#### Private en publieke lijsten

Een waarneemlijst is standaard privé (alleen jij kan jouw waarneemlijst zien), tenzij je tijdens het aanmaken **Publieke lijst** hebt aangevinkt. Hiermee geef je aan dat jouw lijst zichtbaar is voor alle gebruikers op www.deepskylog.be. Jij blijft wel de enige die de lijst kan aanpassen, anderen kunnen hem enkel consulteren of gebruiken bij een zoekopdracht (zoals bv. in Zoek Object).

Je kan achteraf de 'visibiliteit' van een lijst wijzigen door:

> 1. Selecteer in de eerste dropdown box bovenaan onder *Lijst*, je waarneemlijst die je wil wijzigen (jouw lijsten die je publiek hebt gemaakt, worden vooraf gegaan door Public:)
> 1. Typ de naam van de lijst in het tekstvak achter *Nieuwe lijst*
> 1. Vink het vakje *Publieke lijst* aan of uit
> 1. Klik op *Hernoem*

#### Afdrukken en exporteren van een waarneemlijst

Indien je zelf een waarneemlijst hebt aangemaakt of een publieke waarneemlijst bekijkt, kan je deze waarneemlijst ook afdrukken in PDF-formaat en exporteren naar CSV- of Argo Navis-formaat. Dit doe je door bovenaan in de eerste dropdownbox onder **Lijst**, de gewenste waarneemlijst te selecteren. Daarna kan je met behulp van de links onderaan de waarneemlijst, de lijst gaan afdrukken of exporteren.

Je kan volgende PDF-documenten afdrukken (eerst wordt er een popup venster getoond waarin je de naam moet meegeven die bovenaan het document moet worden getoond (standaard is dit de naam van de actieve waarneemlijst)):

> * **Download pdf-bestand**: hiermee wordt er een PDF-document gemaakt in tabelvorm, waarbij op elke lijn de details van het object weergegeven wordt, aangevuld met het paginanummer van jouw standaard atlas, de berekende contrastreserve en optimale vergroting (op basis van jouw standaard instrument, waarneemplaats en ingegeven oculairen/lenzen) en hoeveel keer het object reeds werd waargenomen in DeepskyLog (met X/Y voor nog niet/reeds zelf waargenomen) en wanneer jij het object het laatst waargenomen hebt (indien aanwezig).
> * **Download namen pdf-bestand**: hiermee wordt er een eenvoudig PDF-document gemaakt waarin enkel de namen van de objecten opgenomen zijn. Dit is handig indien je enkel geïnteresseerd bent in de namen van de objecten maar niet in de details ervan (voor bv. gebruik met een GOTO-systeem).
> * **Download details pdf-bestand**: hiermee wordt er een PDF-document gemaakt in twee kolommen met op elke lijn in het kort de details van een object (voorafgegaan door Y of X indien je het object wel/niet gezien hebt en het totaal aantal waarnemingen in DeepskyLog ervan + de datum van jouw laatste waarneming van dat object). Op de lijn(en) daaronder wordt de beschrijving van dat object in de lijst opgenomen. Standaard is dit de NGC-beschrijving, maar deze kan je ook zelf wijzigen in je waarneemlijst (zie hogerop in deze handleiding onder waarneemlijsten).

Daarnaast kan je een waarneemlijst ook downloaden als Argo Navis of CSV-bestand:

> * **Download Argo Navis-bestand**: hiermee download je een objects.argo file waarin alle objecten uit de waarneemlijst opgenomen zijn. Dit bestand is speciaal gemaakt voor gebruikers van Argo Navis digitale deelcirkels. Hiermee kan je de objecten uit je waarneemlijst naar je Argo Navis computereenheid sturen. Alle objecten in je lijst worden automatisch voorafgegaan door de benaming DSL, zodat je deze gemakkelijk terugvindt in je console.
> * **Download csv-bestand**: hiermee download je een CSV-bestand (Comma Separated Value) met alle details van de objecten uit je waarneemlijst. Dit bestand kan je dan inlezen via een rekenblad zodat de gegevens daar beschikbaar zijn.

#### Hernoemen van een waarneemlijst

Je kan de naam van je waarneemlijst wijzigen door:

> 1. Selecteer in de eerste dropdown box bovenaan onder **Lijst**, jouw waarneemlijst die je van naam wil wijzigen (jouw lijsten die je publiek hebt gemaakt, worden vooraf gegaan door Public:)
> 1. Typ de nieuwe naam van de lijst in het tekstvak achter **Nieuwe lijst**
> 1. Klik op **Hernoem**

#### Verwijderen van een waarneemlijst

Je kan een eigen waarneemlijst verwijderen door:

> 1. Selecteer in de eerste dropdown box bovenaan onder **Lijst**, jouw waarneemlijst die je wil verwijderen (jouw lijsten die je publiek hebt gemaakt, worden vooraf gegaan door Public:)
> 1. Klik op **Verwijder de lijst**

> Het verwijderen van een waarneemlijst is definitief en kan achteraf niet meer ongedaan gemaakt worden!

### Contrastreserve

Een handige functie voor geregistreerde gebruikers is het begrip contrastreserve. Dit getal geeft aan of een object al dan niet gemakkelijk zichtbaar is vanop je standaard waarneemplaats met je standaard instrument. De contrastreserve kan volgende waardes aannemen:

> * **>1.00 (licht groen)*: het object is zeer eenvoudig zichtbaar met je standaard instrument en waarneemplaats
> * **1.00-0.50 (donker groen)**: het object is eenvoudig zichtbaar
> * **0.50-0.35 (oranje)**: het object is tamelijk moeilijk zichtbaar
> * **0.35-0.10 (rood)**: het object is moeilijk zichtbaar
> * **0.10--0.20 (licht grijs)**: de zichtbaarheid van het object is twijfelachtig
> * **<-0.20 (donker grijs)**: het object is niet zichtbaar
> * **- (geen waarde)**: de contrastreserve van het object kan niet berekend worden. Enkel voor objecten met een gekende diameter en magnitude kan de contrastreserve berekend worden.

> Om contrastreserves voor objecten te kunnen berekenen, moet je wel een standaard instrument en waarneemplaats opgegeven hebben! Tevens moet er op de waarneemplaats een typische grensmagnitude of SQM waarde ingegeven worden. Lees meer hierover hogerop in deze handleiding.

Eenmaal je een standaard instrument en waarneemplaats met grensmagnitude of SQM waarde hebt ingegeven, worden overal in de DeepskyLog automatisch de contrastreserves berekend voor alle objecten.

> Contrastreserve is een handig hulpmiddel om snel te kunnen bepalen of een object wel/niet zichtbaar zal zijn en wat de invloed van een betere/slechtere waarneemplaats of ander instrument op de zichtbaarheid ervan is. Het getal is evenwel een hulpmiddel en geen absolute garantie voor het wel/niet waarneembaar zijn van het object! Ook ervaring en tijdelijke omstandigheden, gebruikte oculairs etc. spelen een rol bij de waarneming!

### Optimale vergroting

Buiten de contrastreserve die aangeeft of een object gemakkelijk of moeilijk zichtbaar is, heeft DeepskyLog de mogelijkheid om automatisch de optimale vergroting aan te geven waarmee je een bepaald object kan detecteren.
> Deze functie is enkel beschikbaar voor geregistreerde gebruikers en indien je een standaard instrument en standaard waarneemplaats hebt opgegeven! Daarnaast moet je minstens 1 oculair toegevoegd hebben aan je lijst van oculairs opdat een optimale vergroting kan berekend worden.

Als je een lijst van objecten of de details van een object bekijkt, wordt er uit jouw opgegeven lijst van oculairen en lenzen, het oculair (in combinatie met de eventuele lenzen) en de bijhorende vergroting uitgekozen waarmee het object het best gedetecteerd kan worden. Dit is misschien niet het oculair waarmee de meeste details waarneembaar zijn! Het is enkel een hulpmiddel om de meeste kans te maken om het object uberhaupt waar te nemen.

## Tips and tricks

### Persoonlijk overzicht reeds waargenomen objecten van een bepaalde catalogus

De volgende functie is enkel beschikbaar voor geregistreerde gebruikers:

> 1. Klik op **Waarnemers** in het linkermenu onder Overzicht
> 1. In de vijfde kolom van de tabel selecteer je in de dropdown box de catalogus waarvan je wil weten welke objecten je al gezien hebt of niet
> 1. Er wordt een nieuwe ranglijst gegenereerd met enkel die waarnemers die al objecten uit deze catalogus waargenomen hebben. Ga op zoek naar je eigen naam (gebruik eventueel de pijltjes boven en onder de tabel) en klik bij je naam op het oranje getal in de vijfde kolom (onder de dropdownbox met de catalogusnaam)
> 1. Je krijgt nu een overzichtelijke tabel met alle objecten uit die catalogus, met in het groen de reeds door jou waargenomen objecten en in het rood de nog niet waargenomen objecten.

Bovenaan de tabel staat het aantal objecten dat jij waargenomen hebt uit die catalogus en het totale aantal uit die catalogus (bv 62/110 bij Messier betekent dat je reeds 62 Messier objecten hebt waargenomen van de in totaal 110 Messier objecten in de database).

Klikken op een object in een **groen vakje** geeft je al jouw waarnemingen van dat object.
Klikken op een object in een **rood vakje** geeft je de details van dat object (dat je dus nog niet waargenomen hebt).

> Bovenaan de tabel staat er link **Toon met deelobjecten**. Dit genereert een nieuwe tabel, waarin er ook rekening gehouden wordt met objecten die uit meerdere objecten bestaan. Indien je van zo'n object een deelobject hebt waargenomen, maar nog niet het volledige object, wordt dit in het oranje aangeduid. Dit is handig voor oa Arp sterrenstelsels.

### Filteren van objecten uit een lijst van waarnemingen

Indien je een lijst van waarnemingen in DeepskyLog ziet, kan je uit deze lijst van waarnemingen eenvoudig de overeenkomende objecten filteren door onderaan de tabel met waarnemingen op **Filter objecten** te klikken. Je krijgt dan een nieuwe tabel waarin nu de objecten opgenomen zijn die voorkwamen in de voorgaande lijst van waarnemingen. Dit is bv. handig als je zelf een waarneemlijst wil opstellen van objecten die andere waarnemers van DeepskyLog hebben waargenomen, of een lijst van objecten uit jouw recente waarnemingen wil filteren etc.

### Markeren van reeds gelezen waarnemingen (Nieuwe waarnemingen)

Bij het overzicht van Jaarwaarnemingen zal je vooraan elke waarneming, indien je ingelogd bent, een **!-teken** zien staan voor de naam van het object. Dit uitroepteken duidt aan dat je de specifieke waarneming nog niet gelezen hebt. Indien je op een !-teken klikt, duidt je aan dat je die waarneming en alle oudere waarnemingen reeds doorgelezen hebt en dat je die niet meer wil zien in het overzicht van **Nieuwe waarnemingen**. Het voordeel is dat indien je na een aantal dagen terugkeert naar de website, DeepskyLog enkel nieuwe waarnemingen gaat tonen in het overzicht van Nieuwe waarnemingen, die je nog niet gelezen hebt (gemarkeerd met een !).

Je kan ook een hele pagina markeren als gelezen door linksbovenaan in de tabel met waarnemingen op het !-teken te klikken.

### Oplichten van eigen waarnemingen

Standaard worden, als je tenminste ingelogd bent, je eigen waarnemingen in het roze gemarkeerd in de lijst van waarnemingen. Indien je dit niet wenst, kan je boven- of onderaan de lijst met waarnemingen klikken op **Eigen waarnemingen niet oplichten**. Hierdoor wordt deze markering ongedaan gemaakt.

### Kleurcodes bij objecten voor ingelogde gebruikers

Ingelogde gebruikers kunnen in het overzicht van objecten, snel zien welke objecten ze reeds wel/niet gezien hebben. Hiervoor wordt er standaard een kleurencode gebruikt achteraan elk object:

   * Rood: er zijn nog geen waarnemingen van het object geregistreerd in DeepskyLog
   * Geel: er zijn al waarnemingen van het object in DeepskyLog, maar jijzelf hebt het object nog niet gezien
   * Groen: jij hebt het object al beschreven in DeepskyLog
   * Wit: jij hebt het object al beschreven en getekend in DeepskyLog

### Compact en Compact LO

Als je ingelogd bent, krijg je bij het zoeken naar waarnemingen standaard een lijstoverzicht met de geselecteerde waarnemingen. In deze tabel zijn naast de naam van het object, het sterrenbeeld, de waarnemer, het instrument en de datum zichtbaar. Indien je standaard meer details wil zien over elke waarneming, kan je **Compact** selecteren zodat je ook de alternatieve naam van het object en de beschrijving van de waarneming ziet.

De **Compact LO** mode, verdeelt de tabel in 2 delen, met links de waarneming en rechts jouw laatste waarneming van hetzelfde object ter vergelijking (indien aanwezig). Deze mode is handig indien je wil weten wat je zelf kon zien van hetzelfde object.

### Quick Pick

Indien je de details van een object, alle waarnemingen van een object wil opzoeken of meteen een waarneming van een bepaald object wil ingeven zonder dat je het volledige opzoekformulier moet invullen, kan je de naam van een object typen in het tekstveld in het linkermenu onder **Overzicht** en daarna op **Zoek object**, **Zoek waarnemingen** of *Nieuwe waarneming** te klikken. Hiermee kan je respectievelijk de details van dat object bekijken, alle waarnemingen van dat object opvragen of een nieuwe waarneming van dat object invoeren. Dit is een snelle manier om eenmalig iets uit te voeren.

De Quick Pick functie is ook handig om objecten op hun populaire naam te zoeken door bv ''Ring Nebula'' of ''Orion Nebula'' in te vullen in het zoekveld. Indien je de naam van het object niet goed weet, kan je ook gebruik maken van zogenaamde ''wildcards''. Als je bv weet dat de naam van het object met ''Blue'' begint, maar niet meer goed weet of het ''Blue Snowball'' of ''Blue Planetary'' was, typ je gewoon ''Blue%'' in het zoekveld in (je zoekterm gevolgd door een procentteken). De Quick Pick zal dan alle objecten tonen die beginnen met ''Blue'', dus Blue Snowball, Blue Planetary, Blue Flash Nebula... op eenzelfde manier kan je ook een procentteken zetten voor de objectnaam. Zo kan je met ''%ring%'' alle objecten zoeken waarin het woord ''ring'' voorkomt: Broken Engagement Ring, Ring Nebula, Herring Galaxy etc.

### Importeren van waarnemingen uit Astroplanner in Deepskylog

Indien je je waarnemingen standaard bijhoudt in Astroplanner, maar deze ook beschikbaar wil stellen in Deepskylog, kan je volgende procedure volgen om de waarnemingen te importeren (met dank aan Nop van www.astroforum.nl):

In Astroplanner:

> 1. Kies *File--> Export--> Generic Text or Excel file*
> 1. Kies (rechtsonder) *Settings--> Load*
> 1. Voeg http://www.astroforum.nl/bestanden/dslparameters.txt toe als settingsbestand
> 1. Klik op *Export*

Wat je nu hebt, is een csv-bestand (comma separated value) dat je bijvoorbeeld in een rekenblad kan inlezen. Zorg ervoor dat je het formaat behoudt!! De elementaire zaken staan er nu in. Je moet nu wel nog een paar zaken aanpassen: DeepskyLog verwacht namelijk een serie gegevens die afwijken van het Astroplanner formaat!

Tips:

> * Plaats tussen elk object-nummercombinatie een **spatie tussen de catalogusnaam en het catalogusnummer**. M27 (zoals in Astroplanner) slikt DeepskyLog niet, maar wel M 27
> * Zorg dat de datum goed staat anders moet deze manueel aangepast worden in al je ingevoerde waarnemingen!
> * De waarneemlocatie, de telescoop en de oculairs moeten EXACT overeenkomen met DeepskyLog. Pas deze handmatig aan in het bestand.

Met zoek en vervang kan je items als 'seeing' in het DeepskyLog formaat krijgen.

Meer info over het CSV-formaat van Deepskylog: http://www.deepskylog.be/deepsky/index.php?indexAction=add_csv

> Je kunt het dus niet 100% geautomatiseerd doen maar met een beetje handwerk kan je je waarnemingen uit Astroplanner importeren in DeepskyLog. Let op: foutief inlezen in DeepskyLog kan een ramp zijn, omdat je achteraf de waarnemingen één voor één moet corrigeren. Daarom probeer je best enkele waarnemingen in te voeren om te testen en pas als die correct ingevoerd zijn, de overige waarnemingen op dezelfde manier invoeren.

### RSS feeds

DeepskyLog maakt automatisch een RSS feed aan van de meest recente waarnemingen in de database:

http://www.deepskylog.be/observations.rss

Dit wordt aangegeven door het oranje RSS-icoontje in de adresbalk. Indien je hierop klikt, kan je deze feed toevoegen aan je bookmarks. Daarmee kan je snel en eenvoudig de meest recente waarnemingen van DeepskyLog consulteren zonder dat je de site zelf bezoekt. Je kan deze feed ook importeren op je website, blog etc...
