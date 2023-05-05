Welcome to the performance-matters-performance-audit wiki!


# Performance audit

Om de prestaties te onderzoeken, heb ik de website van Steam geanalyseerd. Vervolgens heb ik me gericht op verschillende metrics en heb ik aanbevelingen gegeven om de website sneller en toegankelijker te maken. Dit alles met als doel om de site te optimaliseren.

# Steam

Ik heb eerst de website laten analyseren door gebruik te maken van PageSpeed Insights [pagespeed link](https://pagespeed.web.dev/analysis/https-store-steampowered-com/hiz89ybcxw?form_factor=mobile), hieruit kwamen deze gegevens:

<img width="942" alt="image" src="https://user-images.githubusercontent.com/34092733/233841586-8b3ceeb8-f5df-4edf-9083-ae1b4702b605.png">


Ik kreeg ook een overzicht van 5 categorieën waarop de website verbeterd kon worden op basis van de performance.

<img width="956" alt="image" src="https://user-images.githubusercontent.com/34092733/233841656-93cb87dd-d813-48dd-9a7d-6f551b54640c.png">


Voor het onderzoek zal ik inzoomen op deze vijf metrics om prestaties/performance van een website te optimaliseren:

1. Largest Contentful Paint (LCP)
2. Cumulative Layout Shift (CLS)
3. First Contentful Paint (FCP)
4. Speed Index (SI)
5. Total Blocking Time (TBT)


# Largest Contentful Paint (LCP)

<img width="459" alt="image" src="https://user-images.githubusercontent.com/34092733/236438112-a669df76-1777-46e5-bac6-66a30871cd8b.png">


Largest Contentful Paint (LCP) verwijst naar het moment waarop de belangrijkste inhoud van een website volledig is geladen, bij voorkeur binnen 2,5 seconden. Dit laadproces wordt weergegeven in Pagespeed Insights met behulp van een filmrol die aangeeft wanneer elk element is ingeladen.

<img width="941" alt="image" src="https://user-images.githubusercontent.com/34092733/236438414-4316c780-8bae-42cc-8767-5149de018393.png">

Het grootste probleem ligt hem in de plaatjes die getoond worden. Het zijn namelijk pngs of jpegs. Als advies wordt verteld dat je als bestandsindeling het beste gebruik kan maken van webP of aviv. Dit zorgt voor snellere downloads en minder dataverbruik.

<img width="958" alt="image" src="https://user-images.githubusercontent.com/34092733/236439559-6605799b-cee8-494a-8f58-0d33439be1d4.png">
 

# Cumulative Layout Shift (CLS)

<img width="458" alt="image" src="https://user-images.githubusercontent.com/34092733/236440021-28bb1dc0-ebd8-4e8b-a731-5eb5370cf6a3.png">


CLS (Cumulative Layout Shift) is een meetwaarde die de visuele stabiliteit van een website tijdens het laden bewaakt. Tijdens het laden van de pagina kunnen elementen mogelijk verschuiven, waardoor de layout van de site kan veranderen. Hoe hoger de score, hoe instabieler de site is binnen de viewport. Steam heeft een score van 0.15 wat niet al te best is.

Als je een "width" en "height" specificatie opgeeft voor afbeeldingen en andere elementen op een webpagina, kan dit voorkomen dat de content voortdurend op het scherm verschuift. Dit zorgt voor een meer consistente gebruikerservaring en kan bijdragen aan de visuele stabiliteit van de site.

<img width="945" alt="image" src="https://user-images.githubusercontent.com/34092733/236440958-24185a03-bce0-42d0-ad8f-ea98468e1ac0.png">


# First Contentful Paint (FCP)

<img width="493" alt="image" src="https://user-images.githubusercontent.com/34092733/236441589-b6053f0e-e6ab-49d8-82fa-06b659b29e63.png">

FCP (First Contentful Paint) lijkt sterk op LCP omdat beide metingen de tijd bijhouden die nodig is om de inhoud van een webpagina te laden. Het belangrijkste verschil tussen deze twee metrics is dat FCP, zoals de naam al aangeeft, kijkt naar het eerste element dat geladen is op de pagina. In de onderstaande filmrol kun je zien dat dit bijvoorbeeld de achtergrond kan zijn waarin een afbeelding wordt geladen.

<img width="945" alt="image" src="https://user-images.githubusercontent.com/34092733/236441805-dacccda5-f844-47c1-ad97-642cabfe5bae.png">

In een ideale wereld zou de FCP (First Contentful Paint) snelheid minder dan 1,8 seconden moeten zijn om een goede gebruikerservaring te bieden. Met een tijd van 4,6 seconden is er duidelijk nog veel ruimte voor verbetering.

<img width="953" alt="image" src="https://user-images.githubusercontent.com/34092733/236442428-746022f6-58f8-4020-b0cd-0c7d3db1a7d0.png">

Het grootste probleem bij een trage FCP (First Contentful Paint) ligt vaak bij bronnen die de weergave blokkeren. Het is het beste om deze bronnen te verwijderen of weg te laten. Een andere mogelijke oplossing is het verwijderen van ongebruikte CSS, wat kan bijdragen aan een snellere laadtijd van de pagina.

# Speed Index (SI)

<img width="479" alt="image" src="https://user-images.githubusercontent.com/34092733/236443184-79a86b1c-daf1-4dfc-8c71-f702a1324fa6.png">


De Speed Index meet de snelheid waarmee content visueel wordt weergegeven tijdens het laden van een webpagina, zoals de naam al aangeeft. 

De maximale tijd die hiervoor wordt aanbevolen is 3,4 seconden. Wanneer de laadtijd langer is dan deze aanbevolen tijd, kan dit leiden tot verminderde prestaties en een slechtere gebruikerservaring. De Speed Index van Steam is echter 4,6 seconden, wat aangeeft dat er nog ruimte is voor verbetering om de laadtijd te verkorten en de prestaties van de website te verbeteren.

# Total Blocking Time (TBT)

<img width="476" alt="image" src="https://user-images.githubusercontent.com/34092733/236443533-5a8cf9f6-74a4-4728-a887-18db1714306c.png">


Total Blocking Time is de laatste van de vijf metrics en meet de totale tijd tussen de First Contentful Paint (FCP) en de Time to Interactive (TTI). Deze metric gebruikt milliseconden en om een snelle website te garanderen, wordt aanbevolen om een maximale Total Blocking Time van 200 milliseconden te hebben. Dit betekent dat de website binnen deze tijd moet reageren op de interactie van de gebruiker, zoals het klikken op een link of het invullen van een formulier. Een hogere Total Blocking Time kan leiden tot een trage en frustrerende gebruikerservaring.

<img width="947" alt="image" src="https://user-images.githubusercontent.com/34092733/236444076-87c0202d-1e56-49ca-a01b-e046fc2ef17b.png">

Je ziet hier dat het grootste probleem is dat er veel code van een 3e partij wordt gebruikt. Door dit te beperken kan je al een veel betere TBT hebben.