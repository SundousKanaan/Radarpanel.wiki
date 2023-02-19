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

HTML:

    <body>
       <header>
            <span></span>
       </header>
    </body>

css:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-1.png?raw=true" height="300px" alt="3D-test button css code">


Resultaat:

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-1-resultaat.png?raw=true" height="300px" alt="3D-test button with the code">

### Minder moeite code:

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

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-1-resultaat.png?raw=true" height="300px" alt="3D-test button with the code">