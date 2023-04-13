# API 

een API is eigenlijk een soort 'gereedschapskist' voor softwareontwikkelaars. Het is een set van regels en tools waarmee verschillende softwaretoepassingen met elkaar kunnen praten en gegevens kunnen uitwisselen. Het handige van API's is dat ze ontwikkelaars in staat stellen om gemakkelijk toegang te krijgen tot de functionaliteit van andere applicaties, diensten of platforms, zonder dat ze de onderliggende code hoeven te begrijpen.
Dit is heel belangrijk omdat het het bouwen van moderne applicaties veel gemakkelijker maakt. API's zijn verkrijgbaar in verschillende formaten, zoals REST en GraphQL, en worden gebruikt door ontwikkelaars. 

Voorbeeld 
Stel dat je een mobiele app wilt maken die de huidige temperatuur weergeeft van de stad waarin de gebruiker zich bevindt. In plaats van zelf een weerstation te moeten bouwen en te onderhouden, kun je gebruikmaken van een weersvoorspelling-API zoals OpenWeatherMap of AccuWeather.
Door deze API te integreren in je app, kan je app automatisch gegevens ophalen over de huidige temperatuur en andere relevante weersinformatie op basis van de locatie van de gebruiker. Dit bespaart tijd en kosten en maakt het bouwen van je app veel gemakkelijker.

#  Mijn API
de APi die ik heb gebruikt op mijn site is random jokes over Chuck Norrris.
de API gebruikt de fetch methode om een GET-verzoek te maken naar de URL "https://api.chucknorris.io/jokes/random" en haalt zo de grap op. Vervolgens wordt de opgehaalde JSON-respons geconverteerd naar een JavaScript-object met behulp van de response.json() methode. Daarna wordt de grap getoond op de webpagina door de innerHTML eigenschap van het element met het id "quote" te updaten met de waarde van de data.value eigenschap.

omdat mijn. api niet progressive enhancement is heb ik door middel van  <noscript> een p aan gesproken die naar voren komt als de javascript niet werkt zodat het lijkt dan het programma geen problemen heeft. 