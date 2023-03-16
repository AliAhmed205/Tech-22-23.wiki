<img src="https://user-images.githubusercontent.com/118130116/225484380-6819ee8c-0ffe-446b-b7cb-e2054a275863.png" alt="Version Control Titel" width="30%"><br><br>
Laat me even uitleggen wat version control überhaupt in houdt. Het is het proces van het beheren van wijzigingen in een bestand, zoals bijvoorbeeld code, gedurende de tijd. Het biedt de mogelijkheid om vorige versies van het bestand te bekijken en wijzigingen ongedaan te maken, bijvoorbeeld bij het opsporen van een fout of bug. Vooral in software-ontwikkeling is versiebeheer van groot belang, omdat het ontwikkelaars in staat stelt om samen te werken aan dezelfde code, zonder elkaars werk te overschrijven. Het vereenvoudigt het opsporen en oplossen van bugs en maakt het verbeteren van de code gemakkelijker.

Ik ben gaan zoeken naar andere version control systemen omdat ik benieuwd was naar hoe het daar ging. Hoewel GIT ons aangeraden wordt, vond ik deze version controls:

### ``Mercurial``
[Mercurial](https://www.mercurial-scm.org/about) is een gedistribueerd versiebeheersysteem dat wordt gebruikt om softwarebronnen te beheren en wijzigingen bij te houden. Het is ontworpen om snel, betrouwbaar en intuïtief te zijn, en het biedt veel van dezelfde functies als Git, zoals branches, samenvoeging en taggen. Het belangrijkste verschil tussen Mercurial en Git is dat Mercurial een lichtgewicht, eenvoudige oplossing biedt met minder commando's dan Git.

### `CVS`
[CVS](https://www.nongnu.org/cvs/) (Concurrent Versions System) is een oudere versiebeheerder die oorspronkelijk werd ontwikkeld in de jaren 80. Het wordt nog steeds gebruikt, maar is niet zo populair als Git of Mercurial. CVS maakt gebruik van een client-server architectuur en maakt het mogelijk dat meerdere ontwikkelaars aan dezelfde codebase werken. Het biedt echter niet dezelfde mogelijkheden als moderne versiebeheerders en kan problemen veroorzaken bij het beheren van grote, complexe codebases.

### `GIT`

Ik vind [GIT](https://docs.github.com/en/get-started/using-git/about-git) een handig hulpmiddel waarmee ik wijzigingen in mijn bestanden bij kunt houden en kan samenwerken met andere ontwikkelaars. Het helpt me om overzicht te houden over alle wijzigingen die zijn aangebracht en maakt het eenvoudig om terug te gaan naar een eerdere versie als er iets misgaat. Door Git te gebruiken in mijn theme-builder webapplicatie, kan ik mijn workflow efficiënter maken en beter samenwerken met andere ontwikkelaars. Nu is de vraag: hoe gebruik ik GIT? Wat zijn de commando's die ik kan gebruiken?

***

<img src="https://user-images.githubusercontent.com/118130116/225484966-e53b1a58-d0e9-4870-a6a4-051a64b8b48d.png" alt="Main Branch Titel" width="20%"><br>
Ik maak alleen gebruik van de 'main' branch bij mijn theme-builder web applicatie voor een gestroomlijnd en georganiseerd proces. Het verkleint ook de kans op fouten en conflicten die kunnen ontstaan ​​bij het samenvoegen van verschillende branches. Dit maakt het gemakkelijker om wijzigingen en updates door te voeren en houdt de codebasis schoon en beheersbaar. Ik heb de main branch automatisch kunnen krijgen na het aanmaken van mijn repository. 

### Open de terminal en laad de directory.

Ga naar de command line van je lokale map en navigeer naar de root van de map met `cd` of met `ls`.

<pre><code> cd documenten/themebouwer/lokalemap</code></pre>

Dat kun je ook doen door de map naar de terminal te slepen en de `cd` commando toe te voegen. 

### Initialiseer Git in de map met het commando:

<pre><code>git init</code></pre> 

### Daarna geef je Git de URL van de repository die je wilt verbinden met de lokale map met het commando:

<pre><code> git remote add origin (jouw repository-URL) </code></pre> 

### Voeg de bestanden toe die je wilt uploaden naar de repository met het commando:

<pre><code> git add .</code></pre>

### Maak een nieuwe commit aan met de veranderingen die je wilt uploaden met het commando:
<pre><code>git commit -m "commit message".</code></pre>

### Push de bestanden naar de repository met het commando:
<pre><code> git push -u origin main </code></pre>


Na al deze stappen, wordt de repository geupdate met de nieuwste bestanden die je ook op je lokale computer hebt staan. 

<img src="https://user-images.githubusercontent.com/118130116/225491627-c39b4dda-9ecf-478a-9723-254562925dc4.png" alt="Hoe is het bij mij gegaan" width="40%"> 

Eerlijk gezegd is het bij mij niet vlekkeloos gegaan. Ik had af en toe wel problemen met het uploaden omdat het naar een nieuwe branch werd gestuurd genaamd `master`. Wat niet de bedoeling is volgens het criteria waar ik op beoordeeld wordt. Ik heb het kunnen oplossen doormiddel van een nieuwe repository `(Wat niet de helemaal de oplossende bedoeling was)` maar na een aantal keer opzoeken hoe het moet gaat het helemaal prima. Vooral naar wat ik vond in Studio Visual Code! 

Het pictogram Source Control in de activiteitenbalk aan de linkerkant geeft altijd een overzicht van hoeveel wijzigingen je momenteel hebt in je repository. Door op het pictogram te klikken, worden de details van je huidige repository-wijzigingen weergegeven: `CHANGE`, `STAGED CHANGES` en `MERGED CHANGES`.

<img width="25%" alt="Scherm­afbeelding 2023-03-16 om 03 17 06" src="https://user-images.githubusercontent.com/118130116/225492655-6364c808-5196-4ec7-a34f-41f230c663b8.png"> 
<img width="25%" alt="Scherm­afbeelding 2023-03-16 om 03 17 17" src="https://user-images.githubusercontent.com/118130116/225492747-71f269b7-03f1-4fc0-be21-d0699fc53b97.png">


Door op elk item te klikken, worden de tekstuele wijzigingen binnen elk bestand in detail weergegeven. Houd er rekening mee dat voor niet-opgestelde wijzigingen de editor aan de rechterkant je nog steeds in staat stelt om het bestand te bewerken: voel je vrij om het te gebruiken!

Je kunt ook indicatoren van de status van je repository vinden in de linksonderhoek van VS Code: de huidige tak, onreine indicatoren en het aantal inkomende en uitgaande commits van de huidige tak. Je kunt elke tak in je repository ophalen door op die statusindicator te klikken en de Git-referentie uit de lijst te selecteren.
