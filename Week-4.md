## Maandag

Op maandag 19 juni kreeg ik feedback van opdrachtgever Mark. Het volgende werd besproken:

- De focus op natural processing in de code moet worden verschoven naar de achtergrond in termen van UX/UI. Ik heb aangegeven dat er waarschijnlijk niet genoeg tijd is om de bestaande code toe te voegen aan ons project.
- Mark merkte op dat het geheel nog niet als één geheel aanvoelt, met name onder de chatomgeving op basis van zoekopdracht, activiteiten en nieuwsberichten met een grid.
- Er zijn twee specifieke oproepen nodig voor activiteiten, waarbij specifieke elementen worden gehaald uit de OBA-nieuwsdatabase.
- Stel dat je zoekt naar "voorlezen", dan zou je boeken moeten krijgen die je kunt voorlezen en activiteiten over voorlezen bij de OBA.

Ik ben erachter gekomen dat de tweede coverimagea in de array van de API een beter kwaliteit is dan de eerste. Dit heb ik dan ook in m’n code toegepast om de tweede coverimage in te laden.
Dit stukje code controleert of het tweede element in de `coverimages`-array gedefinieerd is en wijst vervolgens de waarde van dat element toe aan de variabele `img`. Als het tweede element niet gedefinieerd is, wordt een placeholder toegewezen aan `img`.

```js
const img =
    coverimages[1] !== undefined ? coverimages[1] : "./img/placeholder.png";
```

## Dinsdag

Op dinsdag kregen we feedback van Joost, waarin hij de volgende tips en verbeterpunten gaf:

- We moeten de detailitems verder uitwerken.
- We moeten de styling van de chat verbeteren.
- We moeten aandacht besteden aan de UI/UX.

Specifiek voor het conversation model search en de conversation interface:

- We moeten een dialoogpop-up implementeren in de chat, die geleidelijk verschijnt.
- We moeten een scroll-gebaseerde animatie toepassen met CSS.
- We moeten meer vragen stellen in de chat, met behulp van de fusie search-functionaliteit.
- We moeten voorbeeldfunctionaliteiten integreren in het ontwerp.
- We moeten op zoek gaan naar inspiratie op het gebied van conversation interfaces via de website Awwwards.
- Voor de ingelogde staat moeten we informatie zoals leeftijd en woonplaats opvragen, zodat de zoekresultaten gerichter zijn.
- We moeten gebruikmaken van viewtransities met CSS om details geleidelijk weer te geven (progressive enhancement).
- Dit alles moet worden geoptimaliseerd voor gebruik in de Chrome-browser.

Deze week was ik bezig met het refactoren van de code die ik had toegevoegd.

In de `search.js` file heb ik een eventlistener voor de form submit event. Wanneer het formulier wordt ingediend, activeert het een asynchrone functie.

```js
searchForm.addEventListener("submit", handleSearchFormSubmit);
```

Binnen deze functie gebruik ik de fetch function om een POST-request te maken naar /api/search endpoint op de server te sturen. 

```js
try {
    uiState("loading");
    // Send search query to the server
    const response = await fetch("/api/search", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ query: userInput }),
    });
```

De server-side code in de homeController.js  verwerkt dit endpoint. Het ontvangt de request en haalt de query uit de request body en stelt de API URL samen met de benodigde parameters.

```js
export const fetchData = async (req, res) => {
  const publicKey = "api_key";
  const query = req.body.query;

  const apiUrl = "https://zoeken.oba.nl/api/v1/search/?q=" + query;
  const publicKeyParam = `&authorization=${publicKey}`;
  const outputParam = "&output=json";

  const apiUrlWithParams = apiUrl + publicKeyParam + outputParam;
  const corsApiUrl = apiUrlWithParams;
  console.log(corsApiUrl);

  try {
    // Make the API request using fetch
    const response = await fetch(corsApiUrl, {
      headers: {
        "X-Requested-With": "XMLHttpRequest",
      },
    });

    if (!response.ok) {
      // Throw an error if the response is not successful
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    // Parse the response body as text
    const responseBody = await response.text();
    // console.log(responseBody); // Log the fetched data to the console

    // Render the response in the index.ejs template
    // res.render("pages/index.ejs", { responseBody });
    res.json({ data: responseBody });
  } catch (error) {
    console.error("Error:", error.message);
    res.status(500).json({ error: "An error occurred" });
  }
};
```

Vervolgens dien je een verzoek aan de API van de OBA. Als het verzoek naar de API succesvol is (`response.ok`) parse the response body als text.

In de client-side code wordt de response data ontvangen (`responseData`)  en wordt deze verder verwerkt. De zoekresultaten worden weergegeven door de array `responseDataSet.results` door te lopen en dynamisch HTML-elementen te maken.

```js
if (response.ok) {
      const responseData = await response.json();
      const dirtySet = JSON.parse(JSON.stringify(responseData.data));
      searchResults.innerHTML = "";

      if (responseData.data) {
        // Clean up and store the response data for later use
        function removeSpaceFromString(dataThatHasBeenStringified) {
          return dataThatHasBeenStringified.substring(1);
        }
        responseDataSet = JSON.parse(removeSpaceFromString(dirtySet));

        localStorage.setItem(
          "responseDataSet",
          JSON.stringify(responseDataSet)
        );

        // Load and display the items
        loadItems();
        uiState("loading", input.value);
      } else {
        console.log("No results found.");
        uiState("noData");
      }
    }
```

Over het algemeen laat mijn code zien hoe de client-side en server-side op elkaar inwerken. De client-side initieert een verzoek aan de server-side, die de bewerkingen uitvoert en het antwoord terugstuurt naar de client-side voor verdere verwerking.

Tijdens het refactoren kreeg ik nog wel een error:
```js
Uncaught (in promise) Error: A listener indicated an asynchronous response by returning true, but the message channel closed before a response was received"
```

Na wat zoeken op Google naar antwoorden heb ik `event.preventDefault()` toegevoegd boven aan de `handleSearchFormSubmit` function.

## Bronnen
Event: preventDefault() method - Web APIs | MDN. (2023, 7 april). https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault

: The Dialog element - HTML: HyperText Markup Language | MDN. (2023, 13 juni). https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog

View Transitions API - Web APIs | MDN. (2023, 10 mei). https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API

[- npm-pakket: Fuzzy Search: [[link naar npm-pagina](https://www.npmjs.com/package/fuzzy-search)](https://www.npmjs.com/package/fuzzy-search)](npm: fuzzy-search. (z.d.). npm. https://www.npmjs.com/package/fuzzy-search)