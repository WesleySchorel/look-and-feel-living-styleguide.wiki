## Analyseren

Maandag trapte we gezamelijk af met het maken van een interface inventory. Stefan zette een Miro board op en classificeerden we alle componenten die onder een styleguide vallen. 

[Ga naar de interface inventory](https://miro.com/app/board/uXjVPEczOdg=/?share_link_id=896807948032 )

## Ontwerpen

Na de interface inventory zette Stefan het Figma ontwerp op zodat iedereen digitaal het ontwerp in zijn of haar artboard kon uitwerken voor de code.

[Link naar het Figma ontwerp](https://www.figma.com/file/7fbBsSjfXP1JDvlKOW7sYz/Vervoerregio-Amsterdam-Styleguide?node-id=0%3A1&t=Sd8a4FOtPDWqoA81-1 )

### Stefan

De lay-out en globale componenten was mijn taak en ontwerp ik eerst in Figma. Onder lay-out vallen de `header`, de `aside`, `main` en `footer`

<img width="800" alt="Schermafbeelding 2022-11-25 om 11 51 56" src="https://user-images.githubusercontent.com/89298385/203967709-ba31cc45-ab8b-4212-b648-239c1d327b3c.png">

***

### Tom

Om de benodigdheden voor het kleuren component in kaart te brengen heb ik mij bekommerd tot ons Miro-board en gezamenlijk Figma bestand. Op het Miro board had ik al wat informatie direct vanuit de styleguide verwerkt. Ook hebben we gekeken naar de verschillende kleuren categorieën en hoe we deze konden toepassen.

Vervolgens hebben Wesley en ik in een apart [Figma Bestand](https://www.figma.com/file/C12YIboNg77PQXHJPHDXrK/Kleurtjes?t=FhXQsqSrRFsuUR4m-0) meerdere ontwerpen gemaakt. Hierdoor kreeg het ontwerp door middel van divergeren en convergeren steeds meer vorm. Tijdens het bouwen merkte ik dat het ontwerp wel overzichtelijk was, maar niet perse handig. Nadat ik wat aanpassingen had aangebracht, vond ook Wesley het een beter ontwerp.

<img src="https://user-images.githubusercontent.com/112861614/205945727-7db08794-d60a-4612-abee-2e83022df704.png" width="500">

***

### Wesley

Voorafgaand aan de ontwerpfase zijn Tom en ik begonnen met het bekijken van het kleurenstelsel van de huidige website en styleguide van Vervoerregio Amsterdam. We hebben vervolgens samen met ons groepje alle kleuren samen neergezet in ons gezamenlijke miro bord. Vervolgens zijn Tom en ik aan de slag gegaan met het verzamelen van deze kleuren. De ontwerpfase begon met het aanmaken van een gezamelijk Figma bestand samen met Tom. We hebben hier vijf verschillende schetsen gemaakt voor onze kleuren pagina in de style guide. We zijn af en toe naar ons groepje gegaan en hebben om feedback gevraagd en hebben gevraagd wat ze vonden van ons design en of ze het eens waren met onze design keuzes. Toen Tom, ik en de andere tevreden waren met ons design zijn we begonnen aan de bouwfase.

Je kan ons Figma bestand hier vinden: [Figma Bestand](https://www.figma.com/file/C12YIboNg77PQXHJPHDXrK/Kleurtjes?t=FhXQsqSrRFsuUR4m-0)
***


### Tim 

Voor de styleguide heb ik navigatie op mij genomen, hiervoor heb ik een apart figma ontwerp gemaakt! Doordat er een gemeenschappelijk figma bestand was aangemaakt kon ik daar al wat verschillende ideeën uitwerken. Hier is de link naar het persoonlijke ontwerp:

[Figma](https://www.figma.com/file/8dkdRzY0VpT3wrtqOU0eMc/Navigatie-ontwerp?t=yuFMSYS6unmxBIUF-0)

***

### Siem & Tristan

Voor de styleguide hebben wij de buttons voor onze rekening genomen. We zijn begonnen met het kiezen van styling voor de verschillende soorten states van een button. Eerst hebben we in kaart gebracht welke buttons er gebruikt worden op de site van de vervoerregio. Hier kwamen wij tot de conclusie dat ze niet zo veel buttons gebruiken die een focus of active state styling bevatten, maar wel de normale state buttons gebruiken. Hierbij hebben we buttons gemaakt voor de normal, active, focus en hover state.

![image](https://user-images.githubusercontent.com/43402897/203990613-dcd3f036-6dc8-40f3-bdc8-64fd85e1d11f.png)

***


## Amir
Ik moest zorgen om de links te ontwerpen voor de living style guide.
Dit is een beetje hoe mijn ontwerp moest er uit zien
<img width="1725" alt="image" src="https://user-images.githubusercontent.com/81859699/208425162-af816028-c2e1-4e46-8af5-0c9c826cce48.png">



## Bouwen
Voor het bouwen spraken we af dat iedereen eerst een eigen css bestand op zou zetten om merge conflicten te voorkomen. Deze zou dezelfde naamgeving hebben als het html bestand waarin men werkt. Bijvoorbeeld: wanneer iemand het component layout op zich had genomen, werkt hij in de bestanden layout.html en layout.css.

Hieronder bevinden zich alle links van mensen met hun resultaat en component wat ieder had opgepakt. 


### Stefan

De layout is het visuele skelet van de website, daarom had ik vrij snel de layout opgemaakt zodat iedereen daar gebruik van kon maken.
Hiervoor heb ik een eigen .html en .css bestand opgezet.

<img width="1512" alt="Schermafbeelding 2022-11-25 om 11 47 51" src="https://user-images.githubusercontent.com/89298385/203967165-cccd0b1e-ad3b-4edd-9d92-5bc7e289a878.png">

[Layout-component](https://styleguide-vervoerregioamsterdam.student.fdnd.nl/layout.html)

### Tom

Eerst heb ik een geraamte gemaakt waarin later de juiste informatie en kleuren kon worden toegevoegd. Voor de kleuren heb ik op verschillende manieren flexbox gebruikt. De kleuren zijn onderverdeeld in verschillende categorieën, zoals `#contrast-kleuren`. Deze vallen allemaal onder een `.kleuren-uitleg` welke een `flex-direction: column;` heeft. Binnen deze secties zitten `.kleurblokken` die door middel van `flex-wrap: wrap;` alle kleuren responsive kunnen tonen. Een `.item` heeft ook een flexbox, zodat de tekstuele content en kleur vlakken (`.kleurblok`) onder elkaar staan. Om de gradient hoofdkleur breder te maken, heb ik deze met `.item.groot` een `flex-grow: 1;` gegeven. Hiermee pakt die alle overige ruimte in de breedte.

Het doel van het kleuren component was niet alleen de kleuren en bijbehorende hex, rgb waarden te tonen. Maar ook een handige interface te kunnen bieden aan de gebruiker. Om dit te bereiken heb ik ervoor gekozen om de waarden clickable te maken, zodat deze naar het plakbord worden gekopieerd. Hiervoor heb ik even simpel gebruik gemaakt van een inline onclick. Liever had ik een addEventListener gebruikt. Maar aangezien we niet met verschillende branches binnen het team werkte, leek me dit verstandiger.
Een voorbeeld om een hex waarde op te halen ziet er als volgt uit.

inline code:
`<p class="hex" onclick="getValueOfColor(this)">#C9B5B2<img src="copy.svg"></p>`

Binnen een `<script>` tag:

`navigator.clipboard.writeText(kleur.textContent);`

Uiteindelijk vond ik dit best een leuke oplossing, om met weinig code dit voor mekaar te krijgen. Toch vind ik het niet heel verstandig om een stukje tekst als waarde op te halen. Dit is namelijk foutgevoelig, terwijl een lijst in JavaScript dit misschien zou kunnen voorkomen.

Het live [Kleuren Component](https://styleguide-vervoerregioamsterdam.student.fdnd.nl/kleuren.html)

<img src="https://user-images.githubusercontent.com/112861614/205947027-fc5f0ad9-ab27-4d6d-b0f9-7fac444e7c7f.png" width="500">

***

## Tim

We hebben gekozen om de layout van Stefan te gebruiken, hiermee had iedereen dezelfde pagina waar je in kon werken. Dit ging zeker niet vlekkeloos maar uiteindelijk is wel gelukt. Het bouwen ging erg moeizaam, daarom denk ik dat er te lang aan heb gewerkt om eigenlijk iets simpels neer te zetten. 

De pagina is tot stand gekomen doormiddel van grid & flexbox, mooi om het samen te gebruiken, dit had ik nog niet gedaan. 

[Styleguide](https://styleguide-vervoerregioamsterdam.student.fdnd.nl/)

***

## Wesley

We hebben als groepje ervoor gekozen om een template te maken van Stefan zijn Vervoerregio Amsterdam website layout. Door deze keuze heeft elke pagina van onze style dezelfde verhoudingen. Tom en ik hebben in hetzelfde bestand gewerkt doormiddel van Liveshare binnen Visual Studio Code. Hier heb ik de eind schets uitgewerkt in een aparte html en css. Onze schets bestaat uit kleurblokken, deze hebben we gemaakt doormiddel van flexbox. Tijdens het maken van de website heb ik rekening gehouden met de andere onderdelen uit onze styleguide. Denk hier aan typografie. Hierdoor heb ik geprobeert de pagina zoveel mogelijk overeen te laten komen met de andere het werk van de anderen om één geheel te vormen.

![image](https://user-images.githubusercontent.com/112857487/204514806-991bc3bd-2a90-4aee-9328-5e99a6046bf9.png)

Het kleuren component kan hier hier vinden: [Kleuren Component](https://styleguide-vervoerregioamsterdam.student.fdnd.nl/kleuren.html)
***

### Siem & Tristan

Ook wij hebben de layout van Stefan gebruikt. Vervolgens hebben wij hier onze buttons in gemaakt. Tijdens het bouwen waren er wat problemen met de styling van de buttons. De css file die bij Stefan zijn layout hoort, had nog een aantal styling properties voor algemene button elementen waardoor onze buttons een transition kregen. Die was niet de bedoeling dus hebben wij de layout css file ook aangepast en de styling voor algemene buttons verwijderd. 


***

Ik heb heel simple de links gebouwd 


Dit is de live webpagina van de links:
https://styleguide-vervoerregioamsterdam.student.fdnd.nl/links


