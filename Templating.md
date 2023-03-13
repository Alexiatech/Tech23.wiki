Templating 


Templating wordt gebruikt voor het generen van een dynamische inhoud.  Het wordt vaak gebruikt in webontwikkeling en softwareontwikkeling om dynamische pagina's te creëren die gegevens van verschillende bronnen kunnen bevatten. Zoals je header en footer blijven hetzelfde dus maak je Daar een aparte template voor zodat je die in je home page kan zetten. 

Hierdoor kan je verschillende content apart aan te passen zonder dat je hele pagina moet aanpassen. 

Om een te verdiepen welke template engine ik wil gebruiken ben ik gaan onderzoeken welke het beste bij mij past. 

- Express handlebars
- Handlebars
- Ejs 

Heb alle 3 bekeken en onderzocht en daarin bepaald welke template engine het best bij mij past.

Express handlebars 

Express Handlebars is een template engine die gebruikt kan worden met de Express web framework voor Node.js. 

Enkele van de belangrijkste functies van Express Handlebars zijn:

	- Layouts: Het stelt ontwikkelaars in staat om herbruikbare sjablonen te maken voor gedeelde elementen zoals header, footer, en navigatiemenu's.

	- Partials: Het biedt een manier om herbruikbare stukjes van HTML-code te maken die kunnen worden ingevoegd in andere sjablonen (sjablonen zijn templates die dynamisch zijn bijvoorbeeld een zelfde layout hebben maar andere content op een pagina staan zoals, Netflix , instagram of een webwinkel).

	- Helpers: Het stelt ontwikkelaars in staat om aangepaste functies te schrijven die kunnen worden gebruikt om gegevens te formatteren, te manipuleren of te presenteren in de sjablonen.

Handlebars

Handlebars is een JavaScript templating engine die wordt gebruikt om dynamische HTML-pagina's te genereren.

	- Variabelen: om een variabelen in sjablonen wilt aanspreken maakt handlebars gebruik van dubbele accolades {{}}. 

	- Expressies: Handlebars biedt de mogelijkheid om JavaScript expressies in de sjabloon op te nemen. Deze uitdrukkingen moeten worden geplaatst tussen accolades  {{}} en kunnen variabelen, operatoren en functies bevatten.


	- Blokken: Handlebars ondersteunt blokken zoals if/else en meer.  Dit stelt ontwikkelaars in staat om de sjablonen dynamischer te maken door te bepalen welke inhoud moet worden weergegeven op basis van bepaalde content op de site.


	- Partials: Handlebars ondersteunt het gebruik van gedeeltelijke sjablonen, die kunnen worden gebruikt om herbruikbare HTML-fragmenten te maken en deze op verschillende plaatsen in de sjabloon op te nemen. Dit kan tijd besparen en de code overzichtelijker maken.



EJS (Embedded JavaScript) 

EJS (Embedded JavaScript) is een andere populaire template engine die wordt gebruikt om dynamische HTML-pagina's te genereren. 

	- Variabelen: EJS maakt gebruik van <% = variable %> syntax om variabelen in de sjabloon op te nemen. 

	- If-statements: EJS ondersteunt if-statements die programmeurs  om te bepalen welke inhoud moet worden weergegeven op basis van de content op de site. Deze if-statements worden geplaatst tussen <% if (condition) { %> en <% } %> tags.

        - Loops: EJS ondersteunt ook loops zoals for-loops en each-loops, waarmee ontwikkelaars meerdere keren dezelfde HTML-code kunnen genereren. Deze loops worden geplaatst tussen <% for (var i=0; i<array.length; i++) { %> en <% } %> tags.

        - Partials: die kunnen worden gebruikt om herbruikbare HTML-fragmenten te maken en deze op verschillende plaatsen in de sjabloon op te nemen. Dit kan de ontwikkelingstijd verkorten en de code overzichtelijker maken. Het gebruik van includes in EJS wordt bereikt door de <%- include('partial_name') %> tag te gebruiken.


Gekozen template engine:
Ik heb gekozen voor voor EJS omdat dit mij werd aangereden en zag dat best een makkelijk template enige was. Ook omdat de Loops ook erg handig is om te gebruiken voor verschillende pagina’s zodat je niet maar 1 sjabloon kan gebruiken voor 1 pagina maar. 