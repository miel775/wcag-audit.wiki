# Basic Fit
![Screenshot 2024-10-16 103948](https://github.com/user-attachments/assets/82770e6f-330d-4253-b23d-a257a51530e8)
Bij een WCAG-audit wordt er een accesibility test gedaan. Hierbij heb ik gekozen voor Basic-Fit omdat ik daar zelf sport en benieuwd ben of de website wel zo toegankelijk is. Sporten moet voor elke gebruiker mogelijk zijn en de eerste stap voor een sportabbonoment is op de website een sportabbonoment krijgen.

## Lighthousecheck

De score van Basic-Fit is
![image](https://github.com/user-attachments/assets/fcc95cd1-8729-45c3-85f8-5bc81eb4d4f1)

Basic-Fit scoort een mooie score van 88 (accessibility) dus dat is goed er zijn wel een aantal punten waar Basic-Fit verbeteringen kan toepassen op de website. Hier zijn een aantal problemen die zich voordoen op de website naar aanleiding van de Lighthouse check.

### Verbeterpunten

**Geen zoomfunctie**
Er is in de meta text geen zoomfunctie waardoor het voor sommige gebruikers het moeilijker te lezen is. Dit kan je zien aan de meta tag waar [user-scalable="no"] bij staat. Bij de meta tag zou je hier kunnen proberen door de '[user-scalable="no"]' weg te halen en zeker te weten dat de maximum scale niet meer dan 2 is.

**Target hebben geen lettergrootte**
Dit kan problemen geven wanneer je wil navigeren op de pagina. Wanneer ze geen lettergrootte hebben is het moeilijker om hierin te navigeren (wat belangrijk is). Hier zou je een lettergrootte kunnen toevoegen bij de code.

**Kleurcontrast**
Lage contrast bij teksten die oranje zijn en een witte achtergrond hebben. Dit komt vaker voor op de pagina. Dit is lastiger te lezen voor mensen die slecht zien. Dit zou je kunnen oplossen door de kleuren te veranderen waar het meer leesbaar door wordt. Bijvoorbeeld kleuren die zo verschillend mogelijk zijn.

**Headingstructuur**
Een aantal heading structuren staan niet in de goede volgorde dit kan lastig zijn met navigatie. Door alle headings op volgorde te zetten voorkom je dit navigatieprobleem. Controleer de headingstructuur.

### Pluspunten

**TAB-volgorde**
Wanneer je met de TAB-toets wilt navigeren op de website is dit op goede volgorde. 

**Off-screen content**
Alle content die niet op de pagina staat wordt niet meegerekend met de asssistentive technology.

**Plaatjes met ALT-tekst**
Veel plaatjes bevatten alt teksten die een afbeelding goed kunnen beschrijven dit is zeker een pluspunt. Echter wordt niet specifiek beschreven wat de afbeelding inhoud.


**Maakt gebruik van zoomfunctie**
![image](https://github.com/user-attachments/assets/9082efe5-5e2d-4773-9f14-455d5acf2269)

Hierbij kan de webpagina groter worden gemaakt zodat makkelijker te zien is wat er staat.
**List items**
Op de webpagina wordt er gebruik gemaakt van list items waardoor het duidelijk is voor de gebruiker dat het een opsomming is.

## Handmatige check

**Tab select**
Wanneer je een gebied selecteerd geeft hij niet aan wat het selecteert. Daarom is het van belang om <div tabindex="0">Focus me with the TAB key</div> te gebruiken zodat het zichtbaar wordt waar je navigeert.

**Taal**
Er is een verkeerde taal bij de meta tag aangegeven. Aangezien de website in het Nederlands is staat hier vooralsnog Engels.
HTML validator

**Buttons niet goed beschreven**
Als je wilt selecteren voor welke club je je wilt aanmelden dan onstaat er een probleem wanneer je de locatie wilt selecteren. De meeste buttons zijn niet specifiek genoeg beschreven zoals het er visueel staat.
![Screenshot 2024-10-16 143515](https://github.com/user-attachments/assets/7bc195fa-0d34-4539-ad25-3193f734fa10)

**HTML Validator**
- Veel secties hebben geen heading waardoor navigeren van de pagina lastiger is
- Veel HTML elementen staan dubbel
- De juiste taal van de webpagina in de body gezet (<body class="langloc-nl_NL moving">)
- Geen roles gebruiken bij <div> elementen

Inleven in de gebruiker

## Conclusie
De website scoort goed op de toegankelijkheidstest in ieder geval op de Lighthouse test komt het naar voren met een ruim voldoende. Echter als je verder kijkt naar de handmatige test zijn er wat punten die verbeterd kunnen worden. Zo zijn er veel elementen niet specifiek genoeg omschreven om goed te kunnen navigeren. Hier kan aan gewerkt worden door goede beschrijvingen toe te passen. Ook visuele kenmerken kunnen aangepast worden zoals contrast op tekst. Wanneer je een sportabbonoment wilt selecteren is het moeilijk als er niet beschreven staat wat de link betekent deze zijn namelijk genummerd.