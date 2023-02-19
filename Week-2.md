# WEEK 1
In week 2 ben ik begonnen met mijn schets uit week 1 en het toevoegen van werkelementen. Ik probeerde te beginnen met iets simpels, namelijk het bouwen van een 3D-knop die de achtergrondkleur kan veranderen.

HTML:

    <body>
       <section>
            <div>
                <label for="knop"></label>
                <input type="checkbox" id="knop">
            </div>
       </section>
    </body>

css:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1code.png?raw=true" width="80%" alt="3D-test button css code">

Resultaat:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1resutlaaat.png?raw=true" height="300px" alt="3D-test button with the code">
<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1resutlaaat2.png?raw=true" height="300px" alt="3D-test button Resultaat">



<br> De knop werkte zoals verwacht, dus ben ik in eerste instantie begonnen met werken aan de radar en heb ik nagedacht over welke elementen ik in mijn HTML-bestand moest gebruiken.



## CSS gradient 

Ik begon te werken aan het radarscherm waar ik verschillende soorten componenten samen moest tekenen. Ik had het basisidee om het te maken, maar wist zeker dat het veel minder moeite kostte. Het gebruikte repeating-radial-gradient i.p.v radial-gradient.

Met de normale gradient moet ik handmatig alle nummers en percentages aanpassen om een herhalende gradient te krijgen, maar met de repeating gradient hoef ik slechts één regel aan te passen en past de code automatisch de rest van de regels aan.

### gradient code:

HTML:

    <body>
       <header>
            <span></span>
       </header>
    </body>

css:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-1.png?raw=true" height="300px" alt="gradient resultaat code">


Resultaat:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/819e8b745c68971a8cc279e894e5a641e3a408cf/README-images/radar-gradient-1-resultaat.png" height="300px" alt="gradient resultaat">

### Repeating gradient code:

css: 

    background-image:
        repeating-linear-gradient(
        to right,
        transparent 40.5% 50%,
        var(--radar-color) 50% 50.5%,
        transparent 50.5% 60%),

        repeating-linear-gradient(
        transparent 40.5% 50%,
        var(--radar-color) 50% 50.5%,
        transparent 50.5% 60%);

Resultaat:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-2-resultaat.png?raw=true" height="300px" alt="repeating  gradient resultaat">


## @property

Om de zoekindicator in de radar te maken, heb ik een aanwijzer gemaakt met de elementen. Het was echter niet mogelijk om deze te verplaatsen zonder [@property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property) te gebruiken, waarbij ik een variabele moest definiëren en animeren, kon dit door de variabele een beginwaarde te geven en deze te wijzigen.

css:

    background-image:
        conic-gradient(
        from var(--radar-angle, 0deg),
        transparent,
        var(--radar-neon) 44.8deg,
        transparent 45.2deg
        );


    @property --radar-angle {
        syntax: "<angle>";
        inherits: true;
        initial-value: 0deg;
    }


    @keyframes radar{
        0%{
           --radar-angle:0deg;
        }
        100%{
           --radar-angle:360deg;
        }
    }

### Eind resultaat van de radarscherm

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-eind-resultaat.png?raw=true" height="300px" alt="De eind resultaat van de radarscherm">


## Draaiknop

In eerste instantie probeerde ik het selectiemenu te gebruiken om de doelselectieknop te maken, maar dit type menu bleef gesloten en ik kon de opties niet op een geschikte manier aanpassen voor de knop



