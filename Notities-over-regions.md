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