## Deze week in het kort 

Een nieuwe week en een nieuwe uitdaging. Vorige week is het individuele gedeelte van het vak Back-end afgeleverd en deze week zijn we daarom aan de slag gegaan als team. In teamverband is het de bedoeling om de gemaakte features samen te brengen tot één geheel. Om dit een succes te maken zijn verschillende afspraken nodig. 

## Het team 
* Roy - [GitHub](https://github.com/RooyyDoe)
* Lien - [GitHub](https://github.com/nlvo)
* Rowin - [GitHub](https://github.com/Rowin206)

## Het concept 
Na het aanmaken van een tag is het mogelijk deze achter te laten bij een game naar keuze. Per game wordt een lijst bijgehouden met achtergelaten tags. Mocht jij een tag vinden bij een game waar jij eventueel een match mee zou willen ? Dan kan je diegene een super like geven en in vervolg een bericht sturen. 

### Job Story
>**Wanneer** ik opzoek ben naar een gamebuddy voor een specifieke game, **Wil** ik mijn profiel achterlaten, **Zodat** ik door personen met dezelfde interesse in de game gevonden kan worden of andere personen met dezelfde interesse kan vinden.

### Doelgroep
Gamers

## Afspraken
Om tot een juiste samenwerking te komen en consistent in het werk te blijven, hebben wij verschillende afspraken gemaakt. Deze zijn als volgt: 

### Gekozen repository 
De repository Match Tag is gekozen om te gaan gebruiken, vanwege dat over het algemeen de structuur al staat en werkend is. Daarnaast wordt er in deze repository gewerkt met routes en is ervoor gekozen om de twee andere features hierin te gaan verwerken.

### Branches 
De master branch wordt gemerged of aan gewerkt. De master branch wordt afgetakt door de branch 'develop'. Dit is en zal de branch worden die uiteindelijk ook gedeployed wordt. 

Per feature, aanpassing of fix wordt een nieuwe branch gemaakt, die afgetakt wordt van de develop branch. Nadat het klaar is, wordt er een pull request aangemaakt. Deze moet eerst door een ander teamlid worden gereviewed, voordat de branch gemerged mag worden met de develop. Dit geeft wat extra zekerheid, omdat de code herzien wordt. 

### ECMAScript
Om consistent te blijven is er voor gekozen om met ES5 te werken. Zo werkte wij de eerdere weken al in ES5 en hoefde de code om die reden niet aan te passen. We maakte bijvoorbeeld geen gebruik van arrow functions. 

### Template Engine
EJS, twee van de drie leden werkte hier al mee. De repository waarin de features ingebouwd gingen worden, maakte al gebruik van EJS. Ook is er voor EJS gekozen, omdat de aandacht dan niet zozeer hoeft te gaan naar het opnieuw leren van werking van de template engine, maar meer naar het bouwen van (nieuwe) functionaliteiten. 

### Benamingen 
#### Branches 
feat- voor een nieuwe feature
delete- wanneer er code verwijderd moet worden
fix- voor wanneer er code aangepast moet worden

#### Commits 
Berichten in de commits zo kort mogelijk en aansluitend aan wat je heb gedaan. Liefst met korte maar krachtige woorden als: fix, change, add etc. 

### Andere kleine afspraken 
* Single quotes inplaats van dubbele
* Tabs 
* Spaties aangeven door underscores

## Taakverdeling
Naast alle afspraken heeft iedereen zijn of haar eigen taken gekregen. Zodat hij of zij in een specifieke branch aan de code kan werken. 

GitHub beheerder: Rowin
Reviews mogen door iedereen uit het team worden uitgevoerd. 

CSS eindverantwoordelijke: Lien 
### Roy verantwoordelijk voor: 
* Inbouwen van een lijst van games waar de ingelogde gebruiker zijn of haar tag heeft achtergelaten.
### Lien verantwoordelijk voor:
* Inbouwen van een like functie op de detailpagina van geplaatste tag van andere leden.
### Rowin verantwoordelijk voor: 
* Dynamisch maken van de collections

Uiteraard komen gedurende deze twee weken andere taken bij die onderverdeeld zullen worden onder het team. Dit zijn echter de hoofdzaken waar op geconcentreerd gaat worden. Alle uitgevoerde taken zullen terug te vinden zijn onder het kopje ['projects'](https://github.com/Rowin206/DatingApp/projects). 
