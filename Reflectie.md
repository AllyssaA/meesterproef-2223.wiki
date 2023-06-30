# Reflectie laagdrempelig zoeken
Voor de Meesterproef heb ik gewerkt aan het project Laagdrempelig Zoeken. We hebben verschillende functionaliteiten ontwikkeld voor de OBA. Dit omvat onder andere een chat omgeving waarin gebruikers kunnen zoeken in de OBA-catalogus en de volledige OBA-API. We streven ernaar om de ervaring zo toegankelijk mogelijk te maken, daarom hebben we een rustgevende chat-interface ontworpen die de gebruiker een natuurlijke gesprekservaring biedt.

# Wat heb ik geleerd?
Ik heb bewezen dat ik me snel kan aanpassen en weer volledig kan meedraaien in het project, zelfs binnen een beperkte tijdspanne. Gedurende enkele dagen leek het alsof we vastliepen vanwege onduidelijkheden tussen teamleden. Gelukkig verliep de samenwerking soepeler nadat ons team werd opgesplitst. Ik heb persoonlijk stappen kunnen zetten om snel weer op koers te komen, gezien het feit dat we al in week 2 waren van de 5 weken die we hadden voor het project. Ik heb geleerd dat het loslaten van negatieve ervaringen en het richten op positieve vooruitgang essentieel is voor een succesvolle samenwerking. 

Bovendien heb ik waardevolle ervaring opgedaan met het werken in verschillende branches en het oplossen van merge conflicts. Door in verschillende branches en files te werken hebben we onze merge conflicts tot het minimum kunnen behouden. 

# Wat ging er goed?
Als team hebben we succesvol vastgehouden aan onze afspraken met betrekking tot taakverdeling en hebben we elkaar ondersteund wanneer dat nodig was. Om onze werkzaamheden te organiseren, hebben we gebruik gemaakt van het [Projectboard](https://github.com/users/Hoa0/projects/1/views/1) op GitHub. Elke ochtend hadden we een korte stand-up, waarbij we elkaar zowel online als op locatie op school ontmoetten. Aan het einde van de dag kwamen we weer samen om onze voortgang te bespreken en eventuele uitdagingen te benoemen.

Vanaf het begin van het project had ik al besloten om me te verdiepen in de OBA API, omdat ik in een ander project merkte dat ik hier moeite mee had. Door mezelf hier al vroeg in het project in te verdiepen, kon ik mijn team in latere weken sneller ondersteunen bij het oplossen van bugs.

# Wat ging er minder goed?
Ik vond het splitsen van het oorspronkelijke team geen aangename ervaring. Aanvankelijk was ik positief gestemd, maar toen besloot een teamlid om uit het team te stappen, waardoor het team in tweeën werd gesplitst. Dit was een verrassing voor mij en ik had geen idee wat de oorzaak was. Ik voelde me verward en had geen duidelijkheid over het probleem. Uiteindelijk besloot ik om de situatie los te laten, er geen aandacht aan te besteden en door te gaan met het project.

# Wat ben ik trots op?
Ik ben trots op mijn vermogen om een situatie zoals hierboven beschreven achter me te laten en me te richten op wat op dat moment belangrijk was. Het was een uitdaging, maar ik ben erin geslaagd om mijn energie te steken in het project en een werkend concept te ontwikkelen voor de opdrachtgever. Dit gaf me een gevoel van voldoening en trots op mijn doorzettingsvermogen. Het heeft me laten zien dat ik in staat ben om obstakels te overwinnen en mijn doelen na te streven. Mijn toewijding en focus hebben bijgedragen aan het succes van het project. 

# Toepassing Web Design & Development vakken
## Web App from Scratch
>Data management - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html

>Code structure - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI

WAFS heb ik toegepast door te werken met de OBA API. Door de chat function te gebruiken zoek je eigenlijk door de OBA API. Wanneer er een formulier wordt ingediend, wordt de asynchrone functie geactiveerd. Het hoofddoel van dit project is om te kunnen zoeken via de OBA API. Zonder deze functionaliteit zou het project uiteraard geen zin hebben.

[Klik hier](https://github.com/Hoa0/Laagdrempelig-zoeken/wiki/Functionaliteiten#zoeken-door-de-oba-api) om te zien hoe ik dit doe.

Vanwege tijdsdruk heeft ons team besloten om het gebruik van ChatGPT niet langer toe te passen in ons project. Dit inspireerde mij om UI-states te implementeren en zo de natuurlijke taal enigszins na te bootsen door het creëren van verschillende staten. Hierdoor kunnen gebruikers zoekresultaten zien van zowel de OBA API als de OBA-assistent wanneer ze iets opzoeken.


[Klik hier](https://github.com/Hoa0/Laagdrempelig-zoeken/wiki/Functionaliteiten#zoeken-door-de-oba-api) om te zien hoe ik dit heb toegepast.


## CSS to the Rescue
Ik heb niet heel veel nieuws gedaan aan de styling kant dat ik niet al wist. Tijdens design reviews wist ik al dat ik vrij weinig hieraan heb gedaan maar had wel gefocust op de backend gedeelte van het project.

Ik heb een loading state animatie gemaakt voor CSSttR [zie hier](https://codepen.io/AllyssaA/pen/gOQPLge) hier was ik wel een dag of twee mee bezig. De animatie gaat nog niet helemaal soepel, als het boekje terug flipt, verdwaald er een li.


## Human Centered Design
>Testen - Er is elke week getest. Er is een verslaglegging van de tests gedaan waarin de test-opzet wordt behandeld en er is een duidelijke conclusie beschreven met do's en dont's over hoe je goed kan testen.

Wekelijks hebben we met de opdrachtgever getest en gepresenteerd over de voortgang van het project. Wekelijks heb ik de testresultaten en feedback bij gehouden in mijn product biografie kan je meer over lezen.

## Browser Technologies
Hebben we niet toegepast. Eventlisteners hebben we op de client-side geschreven. De belangrijkste functie voor de opdrhtgever was dat een gebruiker door de OBA API kan door zoeken. Doordat we eventlisteners op de client-side hebben gebouwd, werkt progressive enhancement niet voor ons. Met het gebruik van client-side eventlisteners hebben we input nodig van de gebruiker, als we JavaScript uit zouden zetten zou de hele app niet werken.  

## Progressive Web App
>Serverside rendering You’ve implemented serverside rendering and have articulated how it works and why you should want it.

Op de server-side van ons project wordt data vanuit de OBA API opgehaald. Vanuit de client-side wordt een async function getriggered op het moment dat de gebruiker op een catalogus button drukt of iets intypt in chat.

## Real-Time Web
We waren van plan om een chat voor een OBA medewerker toe te voegen als functionaliteit. Dit had geen prioriteit voor de opdrachtgever dus hadden we dit als een `Could have` op onze projectboard staan. Uiteindelijk zijn we er niet aan toe gekomen en de opdrachtgever gaf aan dat we naar de huidige chat van OBA konden linken.