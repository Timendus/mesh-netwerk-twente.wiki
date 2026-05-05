We adviseren deze instellingen, los van de radio preset:

1. Gebruik de **nieuwste firmware** (minstens 1.15)
2. Stel een veilig admin wachtwoord in: `password jouwwachtwoord`
3. Stel goede advert intervallen in:
   * Flood advert interval op minstens 50 uur: `set flood.advert.interval 50`
   * Zero hop interval op 240 minuten: `set advert.interval 240`
4. Zet de nieuwste features aan:
   * Voorkom rondzingende packets: `set loop.detect minimal`
   * Beperk je zendtijd tot 10% duty cycle (wettelijk verplicht): `set dutycycle 10`
   * Stel de goede regions in voor jouw locatie: [deze website](https://dashboard-elburg.f3dp.nl/#tab=region-configurator) levert je de juiste commando's als je je dorp of stad invult (de "basis" set is voldoende)
   * Gebruik 2-byte paths voor eigen adverts: `set path.hash.mode 1`
   * Gebruik middelgrote region voor eigen adverts: `region default nl-ov`
5. En na **elke reboot**, synchroniseer de klok: `clock sync`

Je kunt een deel van deze instellingen via de ["repeater setup" webpagina](https://config.meshcore.io) beheren over USB. Maar voor het meeste moet je toch inloggen via de MeshCore app met je companion node. Het standaard admin wachtwoord is `password` als je dit nog niet hebt gewijzigd.

Na inloggen via de MeshCore app is er onderin een tab "Command Line", waar je bovenstaande commando's in kunt voeren. Een aantal instellingen (advert intervallen, admin password, regions en de klok synchroniseren) kun je ook beheren via de "Settings" tab van de repeater.

## De gedachte achter deze instellingen

De Nederlandse mesh is behoorlijk druk. Doordat er heel veel nodes zijn die adverts verzenden en inmiddels ook behoorlijk veel gebruikers die aan het chatten zijn zitten de radiogolven regelmatig aardig vol. Dat maakt de mesh minder betrouwbaar en minder prettig in gebruik.

Daarom stellen we de repeater zo in dat deze zelf weinig verkeer veroorzaakt en ook zijn best doet om nodeloos verkeer van anderen te beperken. De regions stellen gebruikers van onze repeater ook weer in staat om effectiever hun eigen verkeer te beperken.

Dit lijstje is een versimpeling met bijbehorende commando's van de [eerste zes suggesties van Woodwar.com](https://settings.woodwar.com/nl/) voor de switch naar SF7/CR5.

## Zendvermogen van Heltec v4 nodes

De firmware voor de Heltec v4 is standaard zo ingesteld dat deze zich een beetje "inhoudt", en met ongeveer evenveel vermogen zendt als andere nodes. Mocht je het volledige zendvermogen willen benutten, dan kun je dat met het commando `set tx 22` bewerkstelligen.
