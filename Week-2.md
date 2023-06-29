## Maandag 5 juni 2023

Vandaag hadden we als team een standup met de opdrachtgever (Mark). Tijdens de standup had hij feedback gegeven over het ontwerp. 

Het is de bedoeling om een open chat scherm te hebben en de gebruiker te begeleiden door middel van instructies. Door duidelijke elementen te tonen, kunnen we de gebruiker beter begeleiden. Vanuit de chat kunnen boeken tevoorschijn komen, en ook andere functionaliteiten moeten direct duidelijk worden zodra de site wordt geopend. We creëren dus een webomgeving waarbij de chat de belangrijkste functie is. Er moet ook ruimte worden gemaakt waar de antwoorden terechtkomen. Mark vond de visuele versie rustgevend, dus dat is een positief aspect.

Volgens Mark kunnen we de bestaande navigatie van de huidige site overnemen. Het is belangrijk om voorbeelden van antwoorden en suggesties te tonen wanneer er geen reactie is, om te laten zien dat er interactie mogelijk is. We willen mensen uitnodigen om vragen te stellen.

Het combineren van zoeken door de catalogus en zoeken naar activiteiten is belangrijk. Er is een tabel met activiteiten waar we rekening mee moeten houden. We hebben vrijheid om alles zelf vorm te geven en de gebruikerservaring te verbeteren.

Voor Mark is de API-verbinding en het kunnen opvragen van data een must have.

Van Mark kregen we deze repository als voorbeeld hoe de API wordt in dat project wordt gefetched.

https://github.com/aitestbed/zoekchat

Tijdens het stand-up coaching gesprek met Joost waren we blij om te horen dat hij positief was over onze ideeën. Hij stelde voor om wellicht snel aan de slag te gaan met de interactie van de chatbot en om onderzoek te doen naar Rive/GSAP design.

## Dinsdag/Woensdag 6 en 7 juni

De afgelopen twee dagen heb ik zelfstandig gewerkt aan het implementeren van een functionaliteit waarmee ik via de API kan zoeken op basis van gebruikersinvoer. Vorige week had ik al succesvol een verbinding met de API tot stand gebracht. Tijdens mijn werkzaamheden kwam ik erachter dat ik problemen ondervond bij het ophalen van de data. De data werd namelijk geleverd als een JSON-structuur, maar deze was geformatteerd als een string die vervolgens weer werd omgezet naar een JSON-structuur met behulp van `JSON.stringify()`.

Om de data correct te kunnen verwerken, moest ik de eerste karakter van deze tekenreeks verwijderen, omdat JSON geen spaties en lege tekens toestaat voordat de parsing kan plaatsvinden. Nadat dit was gedaan, kon ik de data uiteindelijk parsen. Het idee was om deze gegevens vervolgens via internet te verzenden, zodat de ontvanger ze kon verwerken. Het was belangrijk dat de specifieke karakters zich op de juiste locatie in de JSON-tekenreeks bevonden, anders zou de parsing niet meer correct verlopen. 

De data die wordt opgehaald word opgeslagen in de dirtyset. Vervolgens test ik met een console.log de data om de gezochte API resultaten te kunnen zien.

```js
const dirtySet = JSON.parse(JSON.stringify(responseData.data))
/** @description removes the first string character. Reason for the function 
is that the dataset received is being tossed around between stringify and 
parse, adding an empty character within the body of the results key */
function RemoveSpaceFromString(dataThatHasBeenStringified) {
	return dataThatHasBeenStringified.substring(1)
}
let responseDataSet = JSON.parse(RemoveSpaceFromString(dirtySet))
console.log(responseDataSet)
```

## Donderdag/Vrijdag 8 en 9 juni

Deze twee dagen heb ik m’n code gerefactored. Roshnie besloot om uit het team te stappen.


![Prototype Week 2](https://github.com/AllyssaA/meesterproef-2223/blob/main/docs/img/prototype-wk2.png?raw=true)
![Prototype Week 2](https://github.com/AllyssaA/meesterproef-2223/blob/main/docs/img/prototype-wk2a.png?raw=true)

# Bronnen
JSON.stringify() - JavaScript | MDN. (2023, 6 april). https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify

[Prototype Week 2](https://github.com/Hoa0/Laagdrempelig-zoeken/tree/14-prototype-wk-2)