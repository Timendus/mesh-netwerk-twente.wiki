*Document over de drukte in januari 2026 -- nu redelijk verouderd*

# Probleem analyse

Door de toenemende hoeveelheid MeshCore packets worden repeaters overspoeld. Repeater nodes geven hierdoor de waarde `2` onder "Debug Flags" op de Status tab. Dat staat blijkbaar voor `ERR_EVENT_CAD_TIMEOUT`, en betekent schijnbaar dat de repeater gedurende 4 seconden niet in staat was om een bericht uit de queue te verzenden. Ook de verhouding verzenden-staat-tot-ontvangen klopt niet meer en loopt snel op. Dat wil zeggen dat een deel van de packets niet wordt gerepeat.

<img alt="repeaters" src="https://github.com/user-attachments/assets/3a365c7f-f81c-42cf-ac66-88fa104005da" />

De repeater links functioneert normaal (Debug Flags `0`, 2.2% repeat-loss na 3 dagen uptime), de repeater rechts heeft het beschreven probleem (Debug Flags `2`, 14% repeat-loss na 9 uur uptime).

_repeat-loss percentage = 100 * (1 - (sent + duplicates) / received)_

# Besproken oplossingen

- Repeaters met snellere CPUs -- Onwaarschijnlijk dat dat helpt
- Max flood hops beperken om packets buiten onze mesh te houden
- Experimenteren met regions om te zien of we verkeer willen whitelisten -- daarover meer uitzoekwerk hieronder
- Hopen dat MeshCore op termijn met een betere routing-strategie komt

# Voorstel oplossing

## Korte termijn

Mijn voorstel is om twee dingen te combineren:

- Als directe, defensieve en hopelijk tijdelijke maatregel: de max flood hops naar 10
- Als eerste stap voor de lange termijn, colaboratieve oplossing: beginnen met regions toevoegen aan repeaters

### Voor de max flood hops

Log in op de repeater en voer dit commando uit op de "Command Line":

```
> set flood.max 10
OK
```

Hiermee beperken we verkeer "van ver weg" en geven we nu even voorrang aan verkeer in onze eigen regio. Zodat de mesh goed blijft werken totdat we een betere oplossing hebben. Mocht dit onvoldoende zijn dan kunnen we dit advies nog bijstellen naar beneden.

### Voor regions

We hebben in overleg in de Mesh Twente Telegram groep besloten om te beginnen met één region `#ens`, in navolging van de IATA codes die al op meerdere plekken in MeshCore-land gebruikt worden.

<img alt="image" src="https://github.com/user-attachments/assets/d9e022a0-ca34-486e-b599-1e22e16e34ae" />

Log in op de repeater en voer deze commando's uit:

```
> region put #ens
OK
> region allowf #ens
OK
> region save
OK
```

Hiermee geef je je repeater de opdracht om berichten die deze region hebben ingesteld door te sturen.

## Middel-lange termijn

Wanneer voldoende repeaters de region hebben ingesteld in onze regio kunnen we die region ook gaan configureren voor channels in de app. Berichtjes naar die channels worden dan alleen nog maar gerepeat door repeaters in de regio, waardoor andere regio's geen last meer hebben van ons lokale verkeer. Het idee is natuurlijk dat andere regio's hetzelfde doen, zodat wij ook minder last hebben van hun packets.

Indien succesvol kunnen de max hops weer omhoog en/of kunnen we meer gebruikers in de regio aan.

## Langere termijn

Mocht dit vriendelijke noaberschap nog niet voldoende helpen èn we de max hops niet verder willen verlagen dan kunnen we verkeer zonder region geheel blokkeren uit onze mesh. Dan zou je naar een zogenaamd "whitelist" systeem gaan waarbij we alleen packets repeaten die de "juiste" regions hebben. Hopelijk is dat niet nodig.

Uiteraard volgen we nauwkeurig de ontwikkelingen van MeshCore, en de aanbevelingen die zij doen. Momenteel wordt afgeraden om met een whitelist systeem te werken:

> Removes the 'F'lood permission for the given region. (NOTE: at this stage NOT advised to use this on the global/legacy scope!!)

Daarom hopen we dat dit niet nodig blijkt of dat MeshCore met een beter alternatief komt. De tijd zal het leren.

***

_Hieronder volgt meer uitzoekwerk en beschrijving van hoe regions precies werken voor de liefhebber._

***

# Regions

Je kunt zowel op een repeater als voor een channel `regions` instellen. Berichtjes in een channel met een gegeven `region` worden alleen maar gerepeat door repeaters die ook flooding toestaan voor die specifieke `region`. Een channel kan maar één enkele region actief hebben, een repeater kan er meerdere hebben.

Standaard staat de boel zo ingesteld dat repeaters maar één region hebben, genaamd `*`, waarvoor flooding is toegestaan. Channels hebben standaard geen specifieke region. Ik vermoed dat channels "zonder region" onder water dezelfde region `*` gebruiken.

## Regions in channels

Je selecteert een region voor een channel door naar de channel te gaan in de app en op de drie puntjes rechtsboven te klikken. Daar kies je voor "Set Region Scope". In dit schermpje kun je verschillende regions aanmaken, en er ééntje actief selecteren voor je channel. Wanneer je meerdere regions hebt toegevoegd kun je ook op de naam van de channel klikken om sneller van region te wisselen.

Wanneer je als gebruiker een region selecteert voor een channel **worden berichten die je in die channel verstuurt alleen nog maar gerepeat door repeaters die expliciet diezelfde region hebben toegestaan**. Kortom; repeaters die region `*` toestaan, staan daarmee **niet alles toe**. Het ziet eruit als een wildcard, maar het werkt dus niet echt zo. Vandaar mijn vermoeden dat channels "zonder region" stiekem region `*` gebruiken.

## Regions op repeaters

Op je repeater kun je regions instellen met behulp van de "Command Line". Zie voor alle commando's de sectie [Region management](https://github.com/meshcore-dev/MeshCore/wiki/Repeater-&-Room-Server-CLI-Reference#region-management-repeater-only) op de Repeater CLI reference van MeshCore. Deze commando's staan **nog niet** in de help sectie van de Command Line in de app.

Je kunt per region, inclusief de default region `*`, instellen of je wel of niet wilt dat flood berichtjes met deze region worden gerepeat door jouw repeater. Dit doe je bijvoorbeeld als volgt:

```
> region get *
 * F                          # De "F" hier betekent dat flooding is toegestaan
> region denyf *
OK
> region get *
 *                            # Flooding is nu niet langer toegestaan
> region save
OK                            # Vergeet niet op te slaan
```

Je repeater zal nu geen flood packets meer repeaten.

Merk op dat `region denyf *` geen invloed heeft op paths, pings of traces. En volgens Andy Kirby in één van zijn video's zou het ook niet moeten belemmeren dat je via flood een pad vindt voor direct messages (maar dat heb ik nog niet kunnen testen). Ik heb ook nog niet kunnen testen of het invloed heeft op flood adverts.

Kortom; een repeater met deze instellingen doet effectief niet meer mee voor channels, maar wel voor ander verkeer.

Wanneer we een eigen regio willen toevoegen en toestaan kan dat zo:

```
> region put #myregion
OK                            # Regions moeten in de app met een "#" beginnen
> region allowf #myregion
OK                            # Region bestaat, maar moet nog expliciet toestemming krijgen
> region get #myre
 #myregion F                  # Merk op dat je niet de hele naam hoeft te typen
> region save
OK                            # Vergeet wederom niet op te slaan
```

Wanneer we nu in de app een region `#myregion` aanmaken, en deze activeren voor een channel, zal deze repeater berichtjes in die specifieke channel wel repeaten. Maar alle repeaters in je omgeving zullen die berichtjes negeren.

## Nog uit te zoeken

- [ ] Worden Flood Adverts wel altijd gerepeat?
- [ ] Klopt het dat gebruikers zonder de juiste region wel berichtjes ontvangen van channels/repeaters met die region?
- [ ] Hoe werkt de hiërarchie van regions? Wat is daar het nut van?
- [ ] Wat is het nut van een Home region? Of doet dat nog niks?