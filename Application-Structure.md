**Index.ejs pagina: **
Dit is de startpagina van mijn applicatie. Hier kan de gebruiker navigeren naar de verschillende onderdelen van de applicatie, zoals de inlogpagina, registratiepagina, en andere functies die beschikbaar zijn.

**Inlogpagina: **
Dit is de pagina waar gebruikers kunnen inloggen met hun gebruikersnaam en wachtwoord. Deze pagina is bereikbaar via de knop rechtsboven op de indexpagina.

**Registratiepagina:** 
Op deze pagina kunnen nieuwe gebruikers zich registreren om toegang te krijgen tot de functionaliteit van de applicatie. Deze pagina is bereikbaar via de inlogpagina of via een knop op de indexpagina.

**Bevestigingspagina: **
Nadat een nieuwe gebruiker zich heeft geregistreerd, wordt deze doorgestuurd naar de bevestigingspagina. Hier kan de gebruiker zijn of haar accountgegevens bekijken en bevestigen dat deze correct zijn.

**Verwijderingspagina:** 
Als een gebruiker besluit zijn of haar account te verwijderen, kan dit worden gedaan via de verwijderingspagina. Deze pagina is alleen bereikbaar als de gebruiker eerst geregistreerd is.

**Errorpagina: **
Als er fouten optreden tijdens het gebruik van de applicatie, zal de gebruiker worden doorgestuurd naar de foutpagina. Hier kan de gebruiker zien wat er mis is gegaan en hoe dit mogelijk kan worden opgelost.

Kortom, de structuur van mijn applicatie begint op de indexpagina, waar gebruikers kunnen navigeren naar de verschillende onderdelen van de applicatie. De inlog- en registratiepagina's zijn bereikbaar vanaf de indexpagina, terwijl de bevestigings- en verwijderingspagina's alleen bereikbaar zijn nadat de gebruiker zich heeft geregistreerd. Als er problemen optreden, kan de gebruiker worden doorgestuurd naar de foutpagina.

## Database 
De database is verbonden met de applicatie via de db-variabele. Deze variabele is geïmporteerd vanuit een externe module en bevat de connectiegegevens voor de database. De gegevens die worden opgeslagen in de database worden uit de formuliergegevens gehaald die zijn ingevuld door de gebruiker en zijn opgeslagen in de req.body-variabele. Deze gegevens worden gecontroleerd op ontbrekende velden en wachtwoordovereenkomst voordat ze worden opgeslagen in de database.

Om de gegevens op te slaan, wordt de insertOne()-functie van de gegevens-collectie aangeroepen en wordt de gebruikersgegevens als parameter doorgegeven. Deze functie voegt de gebruikersgegevens toe aan de database en retourneert een bevestiging wanneer het is voltooid.

Veld | Beschrijving
-- | --
name | De naam van de gebruiker
pwd | Het gehashte en gezouten wachtwoord
email | Het e-mailadres van de gebruiker
country | Het land van de gebruiker
birthday | De geboortedatum van de gebruiker

Op deze manier worden de gegevens van de gebruiker veilig opgeslagen in de database en kunnen ze worden gebruikt om de gebruiker te identificeren en toegang te geven tot de functionaliteit van de applicatie.
