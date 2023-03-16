<img src="https://user-images.githubusercontent.com/118130116/225574639-9963c765-9b4b-4998-a719-254d9a14b86e.png" alt="Application Structure Logo" width="40%"> 

Gebaseerd op theme-builder web app, gebruikt mijn applicatie de Model-View-Controller (MVC) architectuur gebruikt, waarbij de client verzoeken naar de server stuurt en de server antwoordt met de juiste data of view. Wanneer de gebruiker naar de root URL `('/')` navigeert, antwoordt de server met de view die wordt gerenderd met behulp van EJS-templates. Wanneer de gebruiker het formulier indient, verwerkt de server de data en slaat deze op in een MongoDB-database. Vervolgens stuurt de server de bijgewerkte view terug met de nieuwe data.

<img src="https://user-images.githubusercontent.com/118130116/225575522-210b68dc-45a3-48a2-a8fb-327d09e2eb23.png" alt="MVC" width="20%"> 


Wanneer de gebruiker het formulier in de theme-builder.ejs indient, stuurt de client de formulierdata (d.w.z. de thema data) naar de server in een `POST-verzoek`. De data omvat de naam van het thema, de achtergrondkleur, het lettertype, de tekstkleur en een geüploade afbeeldingsfile.

Op de server wordt de data uit het request body gehaald en opgeslagen in een nieuw thema object. De afbeeldingsfile wordt geüpload naar een aangegeven directory met behulp van Multer middleware, en de bestandsnaam en het pad worden opgeslagen in het thema object. Vervolgens wordt het nieuwe thema object opgeslagen in de `MongoDB database` met behulp van de `insertTheme()` functie. Uiteindelijk rendert de server de bijgewerkte view met de nieuwe thema data en stuurt deze terug naar de client.

De routes zijn gedefinieerd in het serverbestand en de controller logica voor elke route is opgenomen in zijn eigen functie. De view templates zijn opgeslagen in een aparte 'views' directory en de model logica voor toegang tot de database is opgenomen in zijn eigen `connectToDatabase()` functie en `insertTheme()` functie. `De body-parser`, `multer` en method-override middleware worden gebruikt om de binnenkomende request data te verwerken, om te gaan met file uploads, en om de `HTTP-methodes` voor `DELETE-verzoeken` te overschrijven, respectievelijk.
