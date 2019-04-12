## Deze week in het kort 

Ik heb wat feedback mogen ontvangen op het eerder gemaakte werk en dat heb ik deze week zo goed als proberen aan te pakken waar nodig. De wijzigingen zijn hieronder verder te lezen, zo heb ik onder andere de feature die ik wil gaan uitwerken veranderd. De plan was om het achterlaten en vinden van de tags uit te werken. Realistisch gezien is dit niet wellicht niet haalbaar door gebrek aan kennis en de deadline. Verder licht ik de nieuwe feature toe, die ik wil gaan uitwerken en breek ik deze in kleinere delen om zo achter de noodzakelijke functionaliteiten te komen. 

## Afbakening
Ik heb een langere tijd lopen struggelen met het concreet krijgen van de feature die ik ga uitwerken. Nu heb ik dit proberen af te bakenen en ben ik tot het volgende gekomen. 

### Job story 
>Wanneer ik op een locatie ben waar ik mijn potentiële match wil ontmoeten, Wil ik mijn profiel achterlaten, Zodat ik door de desbetreffende persoon gevonden en gecontacteerd kan worden.

#### Aanvullende Job Story: 
>Wanneer ik op een locatie ben waar ik mijn potentiële match wil ontmoeten, Wil ik gedropte profielen/tags van anderen vinden, Zodat ik zelf contact kan leggen met mijn potentiële match.

### Doelgroep 
Om aan de eisen en wensen te kunnen voldoen van de gebruiker, heb ik mijn doelgroep afgebakend tot jongeren (18 t/m 30 jaar) die wat meer verlegen en teruggetrokken zijn. Door middel, van de dating app, moet de eerste stap gemakkelijker gezet kunnen worden. 

### Feature 
Na het zoeken van de gewenste locatie, de gedropte tags/profielen zien en het achterlaten van jouw eigen tag/profiel op de desbetreffende locatie. 

## Linting
Als lint maak ik gebruik van eslint, omdat deze na onderzoek één van de betere naar voren kwam. Door de populariteit is er veel informatie over te vinden en ook de setup vond ik erg handig! Door de code, 
>./node_modules/.bin/eslint
kan je aan de hand van enkele vragen in de terminal een start maken met de configuratie van het lint. Ook vond ik guides op het internet, maar vaak stonden hier heel wat regels in, die ik mijzelf niet snel zie gebruiken. 

De volgende rules heb ik zelf handmatig nog toegevoegd, deze leken mij handig:
* indent: ["error", 4], 
//Hiermee zorg ik ervoor dat er altijd 4 spaties worden gehanteerd, zodat code duidelijk is en blijft. Echter geeft dit nog wel eens conflict met de extensie beautify. 

* quotes: ["error", "double"], 
// Hiermee zorg ik ervoor dat er zoveel mogelijk wordt gewerkt met dubbele quotes om consistent te blijven in mijn code. 

* semi: ["error", "always"] 
//Hiermee zorg ik dat ik lijn codes altijd afsluit met een semicolon. Het is regelmatig gebeurd dat ik een error kreeg, doordat ik een semicolon mistte. 

## Extensions
In VSCode maak ik geen gebruik van een kleurschema, omdat ik eigenlijk de standaard wel prima vind en inmiddels eraan gewend ben. Daarentegen maak ik wel gebruik van bepaalde extensies om het coderen ten goede te komen: 

* CodeRunner
Hiermee kan je code (de meeste grote talen, waaronder php/javascript/java/c++) direct in de terminal runnen! 

* Beautify 
Zodat je code snel voor je wordt gestructureerd en weer leesbaar is. Werkt helaas niet altijd even goed, zoals bij het css lint gooit hij alles onder elkaar waardoor je direct al 20+ regels kwijt ben aan alleen het lint. 

* IntelliSense
Officieel zit dit al standaard in VSCode, waardoor je het niet zelf hoeft te installeren. Het vult voor onder andere JS jouw code aan tijdens het typen. 

* IntelliSense for CSS
Hetzelfde eigenlijk als Intellisense maar nu specifiek voor CSS classes. Classes worden tijdens het typen aangevuld met classes die jij hebt aangemaakt in je folder structuur of files die je aan de css file heb gelinked.

## Usability Test
Om tot een goede gebruikerservaring te komen binnen de applicatie, heb ik een usability test opgesteld en uitgevoerd met Stephan Kop. 

### Test
#### Inleiding
Je gaat met gebruik van Match Tag proberen om een potentiële partner te vinden. Dit doe je door een persoonlijk profiel aan te maken en een zoekprofiel (met eisen/wensen van de partner).
Vraag je af waar jij jouw mogelijke partner zou kunnen tegenkomen en navigeer naar de desbetreffende locatie om in vervolg mogelijk een connectie te krijgen met diegene.

#### Context waarin je je bevindt
* Single en opzoek naar een relatie
* Locatie: thuis, maar van plan om naar een locatie te gaan waar jouw interesses liggen

#### Uit te voeren taken
1. Je staat open voor een nieuwe partner in je leven, hiervoor ga je Match Tag gebruiken. Maak een profiel aan.
> √
2. Vind een tag van een gebruiker en zorg voor de eerste connectie met hem of haar.
> √
3. Zorg dat jouw profiel vindbaar wordt voor andere gebruikers.
> √
4. Zorg ervoor dat je meer tags vindt zonder de locatie te verlaten.
> √

#### Vragen na uitvoer:
1. Welke informatie zou je willen weten om iemand als potentiële partner te kunnen benoemen/beoordelen ?
> Absoluut een foto, hoe slecht het ook klinkt, maar dat is toch hetgeen wat best belangrijk is. Het hoeft daarentegen niet meteen de enige informatie te zijn, dus geen vleeskeuring. Daarnaast vind ik het ook wel belangrijk om iets te lezen over zijn/haar, zodat je meteen weet hoe serieus ze het gebruik van de app neemt.

2. Is de huidige weergave (radar) duidelijk te begrijpen waar/hoe tags te vinden zijn ? Of zie je liever een Google Maps achtige interface.
> Dit vind ik juist wel een leuke gimmick. Ik denk dat als je naar iets van Google Maps achtig gaat, het al snel meer lijkt op een navigatie app, dan daadwerkelijk een app om mensen te vinden. Het zou wel iets specifieker kunnen, in de zin van: je ziet op welke locatie je ben. 

3. Zijn er bepaalde gegevens bij het aanmaken van jouw persoonlijke tag, die je liever niet openbaar zou willen hebben ?
> Ik zou het ongemakkelijk vinden als je gematched word met bekenden. Zoals Tinder dat bijvoorbeeld heeft, dat je je Facebook vrienden soms voorbij ziet komen. Gegevens is misschien ook wel een breed begrip, maar wellicht mijn volledige naam niet. Zodat ze me niet direct op Social Media kunnen vinden, dus alleen een voornaam. 

#### Op- en aanmerkingen:
Leuk idee! Het verschil tussen het aanmaken van een eigen tag en een zoek tag was niet direct duidelijk, dus dit zou ik anders noemen of visueel anders maken. Ook karaktereigenschappen vind ik niet echt een goed punt om te beoordelen of filteren of iemand diegene is waar jij opzoek naar ben. Dit is ook best wel iets wat breed kan zijn. Verder denk ik best wel dat dit een leuke maar vooral een app is die verschilt van andere bekende apps. 

## Requirements list 
* Locatie gebaseerde (externe) API 
* Tijd/datum indicator (tag moet verwijderd worden na een bepaalde tijd) 
* Database PER locatie om geplaatste profielen op te slaan
* Database waar tags met gegevens van gebruikers in staan 
* Link tussen de locatie- en tagdatabase, zodat men niet iedere keer opnieuw zijn/haar gegevens hoeft in te vullen bij het achterlaten van een tag
* Foto van locatie
* Locatie aanvuller (zodat men niet de gehele (of foute) locatie hoef in te typen)
* Afbeelding uploader (profiel foto voor tag) 
* Restrictie op uploaden van afbeelding (zodat afbeeldingen niet te klein/groot zijn) 


