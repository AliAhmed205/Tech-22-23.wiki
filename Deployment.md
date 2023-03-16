<img src="https://user-images.githubusercontent.com/118130116/225555974-92121818-7950-4856-ab46-e3c0090d709a.png" alt="Deployment titel" width="30%"> 
<br>
Het doel van het ontwikkelen van een webapplicatie is om deze toegankelijk te maken voor gebruikers, ongeacht waar ze zich bevinden of welk apparaat ze gebruiken. Om dit te bereiken, moet de applicatie op een server worden gehost en via het internet beschikbaar worden gesteld. Er zijn verschillende manieren om een webapplicatie online te zetten, variërend van het hosten van de applicatie op een eigen server tot het gebruik van een cloudserviceprovider. Als ontwikkelaar ga ik ervan uit dat we hiervoor een hosting service gaan gebruiken, aangezien deze optie over het algemeen het meest toegankelijk, flexibel en kosteneffectief is voor kleine tot middelgrote webapplicaties.

<p align="center"><img src="https://user-images.githubusercontent.com/118130116/220921990-3a74e983-36e3-4f28-a45f-b3700752acaa.png" width="100%"></p>

## `HEROKU`

Tijdens het zoeken naar hosting heb ik vernomen dat Heroku een populaire optie is voor het hosten van webapplicaties. Heroku is een cloudplatform dat is ontworpen om het hosten en schalen van webapplicaties zo eenvoudig mogelijk te maken. Het biedt flexibele hostingplannen en een scala aan handige tools en services om de ontwikkeling en implementatie van applicaties te vereenvoudigen.

<img src="https://user-images.githubusercontent.com/118130116/225558823-9b73bd2e-5145-4542-9055-c4ce69f7bcd1.png" alt="Heroku Dashboard" width="40%"> <img src="https://user-images.githubusercontent.com/118130116/225559221-52663305-8792-42c7-a29b-f2e16c408258.png" alt="Server-connectie" width="46%"> 



Als ik mijn theme-builder applicatie op Heroku host, kan ik ook profiteren van de ingebouwde integratie met GitHub. Hierdoor kan ik eenvoudig code pushen naar Heroku vanuit mijn GitHub-repository en profiteren van automatische implementaties wanneer ik een nieuwe versie van mijn applicatie push naar mijn repository. Over het algemeen is Heroku een krachtig en flexibel platform dat veel handige functies en tools biedt voor het hosten en schalen van webapplicaties. Het is zeker het overwegen waard voor mijn theme-builder applicatie,

Een van de grootste voordelen van Heroku is dat het veel van de onderliggende infrastructuur en beheertaken van me overneemt, waardoor ik me kan concentreren op het ontwikkelen van mijn applicatie. Heroku biedt bijvoorbeeld automatische schaling, beheer van serverresources, automatische back-ups en ingebouwde ondersteuning voor populaire tools en services zoals `PostgreSQL` en `Redis`.

### `Hoe zou ik mijn web applicatie er op gebruiken?` <br>

• Maak een account aan op Heroku.com en log in.<br>

• Maak een nieuwe app aan door te klikken op de knop "New" en vervolgens op "Create new app". <br>

• Geef de app een naam en selecteer een regio om de app te hosten. <br>

• Koppel de app aan je GitHub-account door te klikken op "Deploy" en vervolgens op "GitHub".<br>

• Zoek jouw GitHub-repository op en klik op "Connect". <br>

• Selecteer de branch die je wilt deployen en klik op "Enable Automatic Deploys". <br>

• Klik op "Deploy Branch" om de app handmatig te deployen. <br>

<p align="center"><img src="https://user-images.githubusercontent.com/118130116/220921990-3a74e983-36e3-4f28-a45f-b3700752acaa.png" width="100%"></p>


## `Google Cloud Platform`
Google Cloud Platform biedt een breed scala aan services, waaronder hosting van webapplicaties. Een van de belangrijkste voordelen van GCP is de schaalbaarheid van resources, waardoor applicaties kunnen worden geschaald op basis van de vraag. Dit maakt het mogelijk om snel te reageren op veranderende gebruikersbehoeften en om de kosten van hosting te optimaliseren.

<img src="https://user-images.githubusercontent.com/118130116/225560729-d54d48ec-1e4e-4f06-9f67-595142d8fd26.png" alt="Google Cloud Titel" width="50%"> <img src="https://user-images.githubusercontent.com/118130116/225560999-454b8547-1296-4805-af3f-4868563b5afa.png" alt="Google Cloud Server" widht="50%">




Om mijn theme-builder applicatie op Google Cloud Platform te hosten, kan ik een account aanmaken en een nieuwe VM (Virtual Machine) instance lanceren. Ik kan kiezen uit verschillende besturingssystemen en machineconfiguraties, afhankelijk van mijn vereisten en budget. Google Cloud Platform biedt ook ingebouwde ondersteuning voor populaire programmeertalen en ``-frameworks``, ``zoals Node.js``, ``Python`` en ``Java``.

Een ander voordeel van Google Cloud Platform is de integratie met andere Google-services, zoals Google Cloud Storage voor het opslaan van bestanden en Google Cloud SQL voor het hosten van databases. Dit maakt het gemakkelijk om een geïntegreerde oplossing te bouwen voor mijn theme-builder applicatie. Google Cloud Platform biedt ook geavanceerde beveiligingsfuncties, zoals identity and access management (IAM) en network security, die de veiligheid van mijn applicatie kunnen waarborgen. Bovendien biedt het platform uitgebreide monitoring- en loggingtools, waarmee ik de prestaties van mijn applicatie kan volgen en problemen kan oplossen.

In het algemeen is Google Cloud Platform een krachtige en flexibele hostingdienst die veel handige functies biedt voor het hosten en schalen van webapplicaties. Het is zeker het overwegen waard voor mijn theme-builder applicatie, vooral als ik al andere Google-services gebruik in mijn projecten

### `Hoe zou ik mijn web applicatie kunnen zetten op GCP`

• Maak een account aan op GCP (https://cloud.google.com/) en log in.

• Maak een nieuw project aan door te klikken op de knop "Selecteer een project" en vervolgens op "Nieuw project".

• Geef het project een naam en klik op "Project maken".

• Activeer de Cloud Shell door te klikken op het icoon in de rechterbovenhoek van het scherm.

• Maak een nieuwe app aan met de Cloud Shell door het commando gcloud app create uit te voeren en de gevraagde informatie in te voeren. 

• Deploy jouw app met behulp van de Cloud Shell door het commando gcloud app deploy uit te voeren en de gevraagde informatie in te voeren.

• Nadat jouw app is gedeployed, kun je de app openen door te navigeren naar de URL die wordt weergegeven in de Cloud Shell


<p align="center"><img src="https://user-images.githubusercontent.com/118130116/220921990-3a74e983-36e3-4f28-a45f-b3700752acaa.png" width="100%"></p>

Als ik een hosting zou moeten kiezen zou ik toch wel gaan voor `Heroku` omdat het belangrijk is dat alles op tijd weergeven wordt als de server aan het laden is.
