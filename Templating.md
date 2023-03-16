<img src="https://user-images.githubusercontent.com/118130116/225568275-6d3f5ef8-469f-4987-9773-fc8efd3c2919.png" alt="Templating" width="25%"> 

Ik heb onderzoek gedaan naar de EJS templating engine. Een van de voordelen van EJS is dat het erg eenvoudig te gebruiken is en het toestaat om gegevens vanuit de server in HTML-templates in te voegen. Een andere handige functie van EJS is dat het de mogelijkheid biedt om op een schone manier HTML-componenten te hergebruiken met behulp van partials en includes. 

![image](https://user-images.githubusercontent.com/118130116/225568502-beaff1ea-c942-4a26-afcf-4a4f090053c7.png)

<p align="center"><img src="https://user-images.githubusercontent.com/118130116/220921990-3a74e983-36e3-4f28-a45f-b3700752acaa.png" width="100%"></p>

`EJS` stelt mij, als templating engine, in staat om variabelen en logica vanuit de server in HTML-templates te injecteren. Wat goed uitkomt voor mijn Theme-builder applicatie. Ik zou gemakkelijker dynamische webpagina's kunnen maken zonder ingewikkelde JavaScript-code te hoeven schrijven.Een van de dingen die EJS zo handig maakt, is dat het HTML-componenten op een schone manier kan hergebruiken met behulp van partials en includes. Dit betekent dat ontwikkelaars complexe webpagina's kunnen maken door eenvoudigweg meerdere kleine HTML-templates samen te voegen.

`EJS` biedt ook een scala aan handige functies, waaronder loops en voorwaardelijke logica, zodat ontwikkelaars gemakkelijk complexe datastructuren kunnen manipuleren en weergeven op hun webpagina's. Bovendien is EJS een open-source project met een actieve community, wat betekent dat er regelmatig nieuwe functies en verbeteringen worden toegevoegd.

![image](https://user-images.githubusercontent.com/118130116/225569977-d94265dd-f886-462a-bfbb-3df7e74fc6da.png)

Om EJS te installeren, moet je eerst ervoor zorgen dat je Node.js hebt geïnstalleerd op je computer. Node.js is een JavaScript runtime-omgeving waarmee je JavaScript kunt uitvoeren op de server.Als je Node.js al hebt geïnstalleerd, kun je EJS installeren via de Node Package Manager (`npm`) door de volgende stappen te volgen:

### `Open je terminal of command prompt.`
• Ga naar de rootmap van je project waarin je EJS wilt gebruiken.
Voer het volgende commando uit:

<pre><code> npm install ejs --save</code></pre>
Dit commando installeert EJS en voegt het toe als afhankelijkheid in het package.json-bestand van je project.

Als alternatief kun je EJS ook globaal installeren, zodat je het overal op je computer kunt gebruiken. Om EJS globaal te installeren, voer je het volgende commando uit:

<pre><code>npm install -g ejs</code></pre> 

Dit commando installeert EJS globaal op je computer, zodat je het kunt gebruiken in elk project dat je maakt.

Zodra je EJS hebt geïnstalleerd, kun je het gebruiken in je Node.js-projecten door het te vereisen in je code:

<pre><code>const ejs = require('ejs');</code></pre>
Je bent nu klaar om EJS te gebruiken in je project!

<p align="center"><img src="https://user-images.githubusercontent.com/118130116/220921990-3a74e983-36e3-4f28-a45f-b3700752acaa.png" width="100%"></p>

Voorbeeld van hoe mijn code eruit ziet: 
<img width="944" alt="Scherm­afbeelding 2023-03-16 om 10 21 15" src="https://user-images.githubusercontent.com/118130116/225571923-63b21ae6-2fb7-4af6-9437-6952074c8509.png">


