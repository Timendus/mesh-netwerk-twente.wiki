# "Line of sight"

Je kunt verrassend lange verbindingen maken zolang twee nodes elkaar maar kunnen "zien". Hoe meer obstakels er tussen zender en ontvanger zitten, hoe kleiner de kans dat je elkaar ontvangt. En een heuvel of de kromming van de Aarde is al helemaal problematisch.

Daarom wil je een node liefst buiten en liefst zo hoog mogelijk plaatsen. Je muren en je dak zijn een groot obstakel voor radiogolven. En hoe hoger je de node kunt plaatsen, hoe minder gebouwen, bomen en grond er tussen jou en de nodes om je heen zitten. Goede kans dat je zult ontdekken dat er een hoogte is waarboven je opeens wèl een verbinding kunt maken terwijl dat een metertje lager nog niet lukt.

Daarom hebben veel van ons een tweede node op een kleine antennemast op het dak, of aan een hoge paal in de tuin. Als doorgeefluik om ons huis in en uit te komen. En dat is ook waarom we altijd op zoek zijn naar hoge locaties om nodes te plaatsen.

# Een goede antenne

Na de locatie is de grootste bepalende factor de antenne. Antennes kunnen meer of minder geschikt zijn voor de frequentie die we gebruiken, en de manier om daar achter te komen is door de SWR te meten. Een SWR onder de 2 is bruikbaar, maar je wilt het liefst zo dicht mogelijk bij de 1 zitten. Een goede SWR zit onder de 1.2.

Helaas heb je om dat te meten een apparaatje en een beetje handigheid nodig, en lukt dat pas als je de antenne al in bezit hebt. De betrouwbaardere webshops vertellen je niet alleen wat de SWR van hun antennes is, maar laten je ook de grafieken zien waar dat uit blijkt. Het loont dus vaak de moeite om net een paar euro meer uit te geven aan een webshop die die informatie met je wil delen.

Naast de SWR is ook het aantal dBi van de antenne van belang. Dit is een waarde voor de mate waarin de antenne het signaal "buigt" van een bol naar een pannenkoek. Onderstaand plaatje legt dat beter uit. Een hogere dBi is niet persé beter dan een lagere dBi. Een lage SWR en een goede "line of sight" zijn betere indicatoren voor een goed signaal dan een hoge dBi.

<img width="1280" height="1209" alt="image" src="https://github.com/user-attachments/assets/43958222-6bf9-41a1-b5ab-3769cbc08cf9" />

Daarnaast heb je nog richtantennes die het signaal niet naar een pannenkoek "buigen", maar meer zoals een zaklamp in één richting. Dit soort antennes zijn erg nuttig om een lange verbinding te maken, bijvoorbeeld wanneer je in een omgeving zonder andere nodes woont en één goede router wilt bereiken die jou kan aansluiten op de rest van de mesh.

Let ook op dat je tussen de radio en de antenne zo min mogelijk kabel wilt hebben, en van zo hoog mogelijke kwaliteit. Als je een goede antenne hebt gekocht maar toch niet tevreden bent kan het goed zijn dat je kabel te lang is, of teveel signaalverlies heeft. Daarom hangen veel mensen hun node buiten, direct onder de antenne, in een waterdichte behuizing.

# Meer zendvermogen

Het is in Europa toegestaan om met 500mW (27dBm) te zenden in de ISM band waar onze mesh actief is. Zolang je onder de duty cycle van minder dan 10% blijft. Zie ook [de Regeling gebruik van frequentieruimte zonder vergunning en zonder meldingsplicht 2015](https://wetten.overheid.nl/BWBR0036378/2025-07-01#Bijlagen).

De meeste nodes komen echter niet verder dan ongeveer 160mW (22dBm). Ook geeft je aansluiting op de antenne vaak een paar decibel signaalverlies. Dat betekent dat we nog veel vermogen laten liggen. Sommige nodes, zoals de G2 en de Heltec v4 kunnen met meer vermogen zenden. Het is ook mogelijk om het signaal van een node te versterken met een signal booster tussen node en antenne. Soms biedt dat een oplossing om een node te bereiken die je anders niet bereikt.

Je kunt het vermogen van je node beperken in de instellingen. Bij Meshtastic staat dit standaard ingesteld op 27dBm, wat betekent dat je alleen beperkt wordt door het vermogen van je hardware. Bij MeshCore verschilt het per node. Soms helpt een lager vermogen om beter te kunnen ontvangen, of om binnen de grenzen van de wet te blijven. In de Meshtastic app vind je deze instelling onder "LoRa" > "Transmit Power". In de MeshCore app onder "settings" (tandwieltje) voor companion radio's en in de command line voor repeaters (`get tx` / `set tx 27`).

Houd er echter rekening mee dat harder zenden niets doet voor je vermogen om signalen van anderen te ontvangen, waardoor je al snel een asymmetrische verbinding krijgt. Daar gaan we hieronder nog even dieper op in. Een betere "line of sight" en een betere antenne hebben hier geen last van, en zijn daarom een betere eerste keuze om in te investeren. Ook met 160mW kun je 10km+ zenden.

# Asymmetrische verbindingen

Het gebeurt al snel dat je een node wel kunt ontvangen, maar niet kunt bereiken, of andersom. Dat kan aan een verschillend zendvermogen liggen, maar ook aan het type antenne, de plaatsing, reflecties of aan andere omgevingsfactoren. Je kunt dit testen door een traceroute te doen naar nodes om je heen. Als je geen respons krijgt of als je een respons krijgt met veel hops of een slecht signaal in één van beide richtingen, dan heb je een asymmetrische verbinding.

Het is op zich niet erg wanneer een verbinding asymmetrisch is. We maken er bij routers en repeaters gebruik van om packets zo ver mogelijk te verspreiden met zo min mogelijk hops. Maar voor de mesh als geheel proberen we het wel te voorkomen. Anders krijgen we eenrichtingsverkeer van de ene kant van de mesh naar de andere kant, en dat is een stuk minder nuttig.

Wanneer je merkt dat jouw node andere nodes niet (goed) ontvangt kun je spelen met de plaatsing (binnen of buiten, hoogte) en de kwaliteit van de antenne en de antennekabel. Wanneer jouw node niet ontvangen wordt door andere nodes kun je met dezelfde factoren spelen, en daarna ook nog overwegen om met een hoger zendvermogen te werken.