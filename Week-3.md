## Maandag/Dinsdag

Op maandag hebben we de debriefing aangepast vanwege de opsplitsing van het team. Als gevolg hiervan hebben we in een korte tijd een geheel nieuwe planning opgesteld. Op dezelfde dag hebben we snel een prototype ontwikkeld in HTML, CSS en JS, zodat we nog steeds ons prototype van week 2 kunnen presenteren op dinsdag.

![Prototype Week 3](https://github.com/AllyssaA/meesterproef-2223/blob/main/docs/img/week3a.png?raw=true)
![Prototype Week 3](https://github.com/AllyssaA/meesterproef-2223/blob/main/docs/img/week3b.png?raw=true)

Dinsdag hebben we een coachingsgesprek gehad met Joost waarin we het over het team hebben gehad. Het team is opgesplitst en ik ga nu verder met Thuan-Hoa. Samen zijn we een nieuwe repository gestart.

Op 13 juni was opdrachtgever Mark aanwezig op locatie OBA. Tijdens het gesprek zijn de meest voorkomende vragen bij de OBA besproken, evenals enkele verbeterpunten en suggesties:

1. Verbetering van de styling.
2. Klikbaar maken van de entiteiten.
3. Weglaten van belastingaangifte en gemeente.
4. Focus op de catalogus van de OBA.
5. Meer interactiviteit.
6. Mogelijkheid om verschillende routes te nemen naar het gewenste resultaat, gevolgd door een vragenspel.
7. Het creëren van een soort tutorial met een timer, zodat er actie wordt ondernomen als er te lang niets wordt getypt.
8. Mogelijkheid om interactie te hebben met een persoon.
9. Maximaliseren van de interactieve omgeving, zodat de detailpagina zich op dezelfde pagina bevindt als de chat.
10. Zorgen voor een goede flow waarbij elke informatie de gebruiker aanzet tot actie of andere opties biedt.
11. Onderzoek naar de redenen achter het gebruik van andere styling.
12. Duidelijke ontsnappingsmogelijkheid om met een medewerker te praten (bijvoorbeeld met behulp van animatie).
13. Responsive design met focus op mobiele apparaten.
14. Mogelijkheid voor gebruikers om terug te gaan, op te slaan of te downloaden.
15. Mogelijkheid voor gebruikers om iets te doen met de zoekresultaten.
16. De interactie met de "buddy" moet plaatsvinden binnen het chatvenster (Mark moest hier nog over nadenken).
17. Mogelijkheid voor de bot om te zeggen: "Zal ik laten zien hoe het werkt?" als een soort tutorial.
18. Bewustzijn van de hiërarchie van knoppen.
19. Het verschil in uiterlijk tonen tussen de chat met de bot en de chat met een medewerker, terwijl ze zich in dezelfde chat bevinden.
20. Direct tonen van titel en auteur bij de zoekresultaten, en taal met behulp van een afbeelding.
21. De bot kan vragen: "Wil je dat ik de resultaten opsla, kopieer, download of e-mail?" of "Is dit wat je zoekt?" na het tonen van zoekresultaten.

Deze week heb ik samen met @Hoa0 gewerkt aan het refactoren van het fetchen van de OBA naar onze eigen repository. We hebben ook ons eigen project daarin aangemaakt en onze taken toegewezen.

## Woensdag

Vandaag had ik een code review met Robert, waarin ik aangaf dat ik het gevoel had dat ik niet op schema lag vanwege de opsplitsing van ons team.

Samen met @Hoa0 zijn we bijeengekomen om al onze taken op het projectboard te zetten en om labels toe te wijzen met behulp van de MOSCOW-methode en taken te verdelen.

## Donderdag

Op 15 juni vond de design review plaats met Vasilis. Tijdens de review zijn de volgende punten besproken:

1. Zoeken naar een grid-oplossing.
2. Ondersteuning en fixatie van de bovenste elementen.
3. Overflow van de resultaten.
4. Het advies om minimaal 5 minuten te besteden aan het toevoegen van CSS telkens wanneer er een nieuwe functionaliteit wordt toegevoegd.

Ik heb toegegeven dat ik weinig aandacht had besteed aan het ontwerp, omdat ik vooral bezig was met het laten werken van de API.

Op donderdag 15-06 hebben we feedback ontvangen van opdrachtgever Mark. De tekst is nu beter leesbaar, wat positief is. Er is echter opgemerkt dat de assistent nog te veel ruimte inneemt en dat we de assistent functioneler moeten maken. Een suggestie is om de assistent aan de tekst vast te zetten.

Daarnaast is er gevraagd om meer ruimte ("lucht") tussen de knoppen te creëren. Verder werd er opgemerkt dat de assistent de optie zou moeten bieden om met een medewerker te chatten. Het werd benadrukt dat een popup mogelijk niet goed zou werken als chat functionaliteit.

Er is ook aangegeven dat we aandacht moeten besteden aan de verstrekte code en beoordelen of deze voor ons geschikt is of niet.

Deze feedback punten zijn besproken met opdrachtgever Mark en zullen in overweging worden genomen tijdens het vervolg van het project.

## Loading state
Daarnaast ben ik begonnen met het implementeren van de "loading state". Ik heb een codepen aangemaakt om wat CSS te testen. Ik vond het leuk om een animatie te maken waarbij een boek opengaat en de pagina's van links en rechts openvouwen tijdens de "loading state". Je kunt de animatie bekijken op deze link: [CodePen](https://codepen.io/AllyssaA/pen/gOQPLge).

De loading state-animatie is nu ook geïmplementeerd in het project. Hiervoor heb ik een bestand genaamd "ui.js" aangemaakt.

```js
const loading = document.querySelector(".loading");
// remove loading animation
export function loadingIsDone() {
  loading.remove();
}

// WIP states
export function uiState(typeState, param = "") {
  const h1Text = document.querySelector("h1");
  const searchForm = document.getElementById("searchForm");
  const searchResults = document.getElementById("searchResults"); // Add this line
  // const element = document.querySelector('.collections')
  // const collection = document.querySelector('.collection')
  const h2Text = document.createElement("h2");
  // const removeH2 = document.querySelector('.collections h2')

  // when something is wrong with data/api
  if (typeState == "noData") {
    h1Text.textContent = "Sorry, er ging iets mis. Kan resulten niet ophalen.";
  }
  // search doesn't return anything
  else if (typeState == "loading") {
    loading.style.display = "block";
    h1Text.textContent = `Gevonden resultaten voor ${param}`;
  }
  //searched
  else if (typeState === "searched") {
    if (removeH2 >= "") {
      console.log("nothing to remove");
    } else {
      removeH2.remove();
      console.log("removed executed");
    }
    h1Text.textContent = `Resultaten voor: ${param}`;
  } else if (typeState === "entree") {
    h1Text.textContent = "";
  }
}
```



