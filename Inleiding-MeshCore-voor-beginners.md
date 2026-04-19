# Rollen

MeshCore maakt onderscheid tussen "companion" nodes en "repeater" nodes. De eerste zijn om mee te communiceren vanaf je smartphone, en zullen geen berichten van andere nodes duursturen. Daarvoor is de tweede categorie; repeaters kunnen niets anders dan berichten van andere nodes herhalen. Je kunt er verder niet mee verbinden.

Het maakt het leven makkelijk om er van elk één te flashen. Dan kun je beter trouble-shooten of je nodes goed werken en er gewoon niemand in de buurt is, of dat je iets verkeerd hebt ingesteld. Hang je repeater op zolder of liever nog op het dak en alles wat er op de mesh gebeurt wordt netjes herhaald voor je companion node in de woonkamer.

In tegenstelling tot Meshtastic hoef je je geen zorgen te maken dat je met de rollen van je nodes je buren tot last bent. Alleen: als er om je heen al plenty repeaters aanwezig zijn dan kun je het waarschijnlijk beter laten om er nog eentje extra toe te voegen. Elke repeater herhaalt elk ontvangen bericht. Meer (onnodige) repeaters per vierkante meter zorgt dus voor meer onnodig radioverkeer, waardoor er minder "airtime" overblijft voor berichten.

# Instellingen

De instellingen voor de radio zijn voor het gemak georganiseerd in "presets". Daardoor hoe je niet handmatig een hele set aan parameters in te stellen. We zitten voor MeshCore op moment van schrijven op de "EU/UK (Narrow)" preset. Er is sprake van dat er binnenkort een eigen "Netherlands" preset komt, omdat het plan is om wat te wijzigen in de radio-instellingen. Mocht die nieuwe preset al bestaan wanneer je dit leest, dan kun je beter voor die preset kiezen. Na het instellen van de preset moet de node worden herstart, anders wordt deze niet van kracht.

Zie voor de juiste instellingen voor een repeater het artikel [[Instellingen voor MeshCore repeaters]].

# Hoe adverts werken

Adverts zijn de manier waarop je aanwezigheid in de mesh wordt gedeeld met andere nodes. Flood Advert betekent dat alle repeaters dat bericht mogen herhalen, in tegenstelling tot een Zero-hop Advert die niet herhaald mag worden.

Standaard sturen repeaters elke twaalf uur een Flood Advert. Tenzij de beheerder van de repeater dat netjes op 50+ heeft ingesteld. Companion nodes sturen alleen Adverts wanneer de gebruiker daarom vraagt. Het kan dus best een paar dagen duren voordat je echt ziet wat er zich om je heen bevindt.

Wanneer je companion node adverts van andere nodes ontvangt worden deze standaard toegevoegd aan de contactenlijst. Dat vinden veel mensen geen prettig gedrag, omdat er nogal veel nodes in Nederland zijn. In de instellingen (onder "Contact Settings") kun je dit aanpassen. Je kunt dan handmatig gewenste nodes aan je contactenlijst toevoegen vanuit de "Discover contacts" lijst (onder de drie puntjes rechtsboven op de home pagina).

Let op: twee companions kunnen alleen met elkaar chatten wanneer ze elkaar wederzijds in de contactenlijst hebben staan. Ook beheer je repeaters door erop te klikken vanuit je contactenlijst. Daarom is het relevant om je contactenlijst een beetje netjes te beheren.

# Op de kaart zetten

De MeshCore app kent twee kaarten; het tabblad "Map" rechts onderin de app waarin alle nodes verschijnen die je zelf hebt gezien op de mesh en de "Internet Map" die je kunt bereiken via het hoofdmenu (drie stipjes rechtsboven). Wanneer je een positie instelt voor je nodes dan verschijnen deze automatisch op de eerste kaart, maar niet op de Internet Map.

Er is een andere procedure voor companion nodes en repeaters om jezelf ook op de Internet Map te zetten:

Voor companion nodes ga je naar het hoofdscherm, klik je rechts bovenin op de drie puntjes en dan op 'Internet Map'. Daar klik je wederom op de drie puntjes en kies je voor 'Add me to the Map'.

Voor repeaters (en room servers) ga je naar de "Contacts" tab op het hoofdscherm en klik je op de drie puntjes naast de betreffende repeater. Kies "Share" en dan "Upload to Internet Map".

Door op de afbeelding hieronder te klikken kom je op een actuele kaart met posities van nodes:

[<img src="https://github.com/user-attachments/assets/98ca4fa1-fb90-4ee1-a147-fe7dfc873e0a" />](https://map.meshcore.dev/?zoom=12&lat=52.2703&lon=6.7592)

