# Rollen

MeshCore maakt onderscheid tussen "companion" nodes en "repeater" nodes. De eerste zijn om mee te communiceren vanaf je smartphone, en zullen geen berichten van andere nodes duursturen. Daarvoor is de tweede categorie; repeaters kunnen niets anders dan berichten van andere nodes herhalen. Je kunt er verder niet mee verbinden.

Het maakt het leven makkelijk om er van elk één te flashen. Dan kun je beter trouble-shooten of je nodes goed werken en er gewoon niemand in de buurt is, of dat je iets verkeerd hebt ingesteld. Hang je repeater op zolder of liever nog op het dak en alles wat er op de mesh gebeurt wordt netjes herhaald voor je companion node in de woonkamer.

In tegenstelling tot Meshtastic hoef je je geen zorgen te maken dat je met de rollen van je nodes je buren tot last bent. Een extra repeater toevoegen aan de mesh maakt deze alleen maar sterker.

# Instellingen

We zitten voor MeshCore op de "EU/UK (Narrow)" preset. Zorg ervoor dat je je nodes reboot na het instellen van deze preset, anders wordt ze niet echt van kracht. Na elke reboot van een repeater moet je ook even de klok synchroniseren via de settings van de repeater.

De firmware voor de Heltec v4 is standaard zo ingesteld dat deze zich een beetje "inhoudt", en met ongeveer evenveel vermogen zendt als andere nodes. Mocht je het volledige zendvermogen willen benutten, dan kun je dat met het commando `set tx 22` in de "Command Line" tab van de repeater bewerkstelligen.

Adverts zijn de manier waarop je aanwezigheid in de mesh wordt gedeeld met andere nodes. Flood Advert betekent dat alle repeaters dat bericht mogen herhalen, in tegenstelling tot een Zero-hop Advert die niet herhaald mag worden.

Standaard sturen repeaters elke 3 uur een Zero-hop Advert en elke twaalf uur een Flood Advert. Tenzij de beheerder van de repeater dat anders heeft ingesteld. Companion nodes sturen alleen Adverts wanneer de gebruiker daarom vraagt. Het kan dus best even duren voordat je echt ziet wat er zich om je heen bevindt.

# Op de kaart zetten

De MeshCore app kent twee kaarten; het tabblad "Map" rechts onderin de app waarin alle nodes verschijnen die je zelf hebt gezien op de mesh en de "Internet Map" die je kunt bereiken via het hoofdmenu (drie stipjes rechtsboven). Wanneer je een positie instelt voor je nodes dan verschijnen deze automatisch op de eerste kaart, maar niet op de Internet Map.

Er is een andere procedure voor companion nodes en repeaters om jezelf ook op de Internet Map te zetten:

Voor companion nodes ga je naar het hoofdscherm, klik je rechts bovenin op de drie puntjes en dan op 'Internet Map'. Daar klik je wederom op de drie puntjes en kies je voor 'Add me to the Map'.

Voor repeaters (en room servers) ga je naar de "Contacts" tab op het hoofdscherm en klik je op de drie puntjes naast de betreffende repeater. Kies "Share" en dan "Upload to Internet Map".

Door op de afbeelding hieronder te klikken kom je op een actuele kaart met posities van nodes:

[<img width="1001" height="878" alt="image" src="https://github.com/user-attachments/assets/3088735f-2481-4690-bbbd-6d47c5ee5f5f" />](https://map.meshcore.dev/?zoom=12&lat=52.2703&lon=6.7592)
