# Rollen

De rollen `CLIENT`, `CLIENT_MUTE` en `CLIENT_BASE` zijn veilig om in Twente te gebruiken. We raden `CLIENT` of `CLIENT_BASE` aan voor nodes op je dak, mast of zolder en `CLIENT_MUTE` voor nodes die je bij je draagt. Een node op je auto kun je beter de rol `CLIENT` geven dan `CLIENT_BASE`, zodat deze de node op je dak niet overstemt wanneer je voor je deur geparkeerd staat.

We proberen de `ROUTER` en `ROUTER_LATE` rollen te behouden voor nodes op strategische plaatsen. Gelieve die niet te gebruiken tenzij jouw node door zijn hoge plaatsing en vermogen echt een bijdrage levert aan de mesh. Meshtastic is de rol REPEATER aan het uitfaseren, maar daarvoor geldt hetzelfde.

# Posities

Het is fijn als de posities die je nodes delen een beetje kloppen. Dit helpt ons om te begrijpen welke verbindingen we wel en niet kunnen leggen, en geeft houvast bij het plannen van nieuwe locaties om de mesh te versterken.

Wanneer je niet de exacte locatie van je nodes wilt delen vragen we je om de nauwkeurigheid van je positie in het LongFast channel in te stellen op maximaal een paar honderd meter. Standaard staat deze op zo'n 3 kilometer, wat een erg onoverzichtelijke kaart geeft. Deze nauwkeurigheid vind je niet onder positie, maar moet je aanpassen in de instelling van het LongFast channel.

Door op de afbeelding hieronder te klikken kom je op een actuele kaart met posities van nodes. Indien jouw nodes een node kunnen bereiken die is verbonden met het Internet (groene bolletjes) kun je hier goed zien of jouw positie correct wordt doorgegeven:

[<img width="1039" height="928" alt="image" src="https://github.com/user-attachments/assets/ce323950-0a26-4e0b-bc38-8397805c99e0" />
](https://map.meshnet.nl/?lat=52.31897292691066&lng=366.60861968994146&zoom=11#)

# Neighbour Info

Zoals je op de kaart kunt zien is het mogelijk om naast je positie ook te delen welke nodes jouw node ontvangt. De zogenaamde Neighbour Info. Deze informatie zorgt voor de blauwe lijnen op de kaart, wat een goede indruk geeft van de bestaande verbindingen.

Wanneer je een node hebt die verbonden is met het Internet en met [MQTT](https://www.meshnet.nl/wiki/MQTT) is het eenvoudig. Je hoeft alleen de Neighbour Info module aan te zetten en de node zal elke paar uur de juiste informatie doorsturen naar de MQTT server.

Voor nodes die niet verbonden zijn met MQTT heeft Meshtastic het helaas recent een stuk lastiger gemaakt. Je kunt in de instellingen van de Neighbour Info module aangeven dat deze ook via LoRa moeten worden verzonden. Op die manier kunnen ze, net zoals je positie, via een node die wel online is alsnog op de kaart komen. Echter werkt dit alleen op het primaire kanaal, en sinds recent niet meer wanneer je primaire kanaal op het standaard kanaal staat ingesteld. _LongFast als primaire kanaal werkt dus niet in combinatie met Neighbour info_.

De enige manier om daar omheen te werken is door je primaire kanaal op een eigen privé-kanaal in te stellen en LongFast als secundair kanaal toe te voegen. Het gebruikte privé-kanaal moet óók toegevoegd zijn aan nodes die online zijn via MQTT, zodat deze de Neighbour info kunnen ontvangen en door kunnen zetten naar de server. Dit hoeft voor de ontvangende node niet het primaire kanaal te zijn, maar vergeet niet om de uplink aan te zetten voor dit kanaal.