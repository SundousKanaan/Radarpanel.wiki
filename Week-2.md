# WEEK 2
In week 2 ben ik begonnen met mijn schets uit week 1 en het toevoegen van werkelementen. Ik probeerde te beginnen met iets simpels, namelijk het bouwen van een 3D-knop die de achtergrondkleur kan veranderen.

**HTML:**

    <body>
       <section>
            <div>
                <label for="knop"></label>
                <input type="checkbox" id="knop">
            </div>
       </section>
    </body>

**css:**

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1code.png?raw=true" width="80%" alt="3D-test button css code">

**Resultaat:**

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1resutlaaat.png?raw=true" height="300px" alt="3D-test button with the code">
<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/button1resutlaaat2.png?raw=true" height="300px" alt="3D-test button Resultaat">



<br> De knop werkte zoals verwacht, dus ben ik in eerste instantie begonnen met werken aan de radar en heb ik nagedacht over welke elementen ik in mijn HTML-bestand moest gebruiken.

<hr>

## CSS gradient 

Ik begon te werken aan het radarscherm waar ik verschillende soorten componenten samen moest tekenen. Ik had het basisidee om het te maken, maar wist zeker dat het veel minder moeite kostte. Het gebruikte repeating-radial-gradient i.p.v radial-gradient.

Met de normale gradient moet ik handmatig alle nummers en percentages aanpassen om een herhalende gradient te krijgen, maar met de repeating gradient hoef ik slechts één regel aan te passen en past de code automatisch de rest van de regels aan.

### gradient code:

**HTML:**

    <body>
       <header>
            <span></span>
       </header>
    </body>

**css:**

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-1.png?raw=true" height="300px" alt="gradient resultaat code">


**Resultaat:**

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/819e8b745c68971a8cc279e894e5a641e3a408cf/README-images/radar-gradient-1-resultaat.png" height="300px" alt="gradient resultaat">

### Repeating gradient code:

**css:**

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

**Resultaat:**

<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/radar-gradient-2-resultaat.png?raw=true" height="300px" alt="repeating  gradient resultaat">

<hr>

## @property

Om de zoekindicator in de radar te maken, heb ik een aanwijzer gemaakt met de elementen. Het was echter niet mogelijk om deze te verplaatsen zonder [@property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property) te gebruiken, waarbij ik een variabele moest definiëren en animeren, kon dit door de variabele een beginwaarde te geven en deze te wijzigen.

**css:**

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

<hr>

## Draaiknop

In eerste instantie probeerde ik het selectiemenu te gebruiken om de doelselectieknop te maken, maar dit type menu bleef gesloten en ik kon de opties niet op een geschikte manier aanpassen voor de knop.

**Draaiknop versie 1**

**HTML:**

       <select>
            <option>option1</option>
            <option>option2</option>
            <option>option3</option>
       </select>
    
**css:**



<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/Draaiknop-v1.png?raw=true" height="300px" alt="Draaiknop versie 1">

**Draaiknop versie 2**

Ik heb een ul gebruikt en elk label in een li geplaatst, maar ik had problemen om de tekst van het label precies in het midden te krijgen. Daarom heb ik gebruik gemaakt van li::after en deze in het midden van de li's gepositioneerd.

**HTML:**

                <ul>
                    <li>
                        <label>
                            <input type="radio" name="kleur" value="uit">
                        </label>
                    </li>
                    <li>
                        <label>
                            <input type="radio" name="kleur" value="optie1">
                        </label>
                    </li>
                    <li>
                        <label>
                            <input type="radio" name="kleur" value="optie2">
                        </label>
                    </li>
                    <li>
                        <label>
                            <input type="radio" name="kleur" value="optie3">
                        </label>
                    </li>
                </ul>

**css:**

                  body main form ul{
                  min-width: 5em;
                  max-width: 7em;
                  aspect-ratio: 1;
                  border-radius: 50%;

                  list-style: none;

                  grid-column-start: 3;
                  grid-column-end: 4;

                  grid-row-start: 2;
                  grid-row-end: 3;

                  display: grid;
                  grid-template-columns: 1fr;
                  grid-template-rows: 1fr;
                  justify-items: center;
                  align-items: center;

                  position: relative;
                  top: -1em;

                  background-image: linear-gradient(45deg,  var(--button-color) 10%, rgb(255, 255, 255) ,  var(--button-color) 90% );

                  box-shadow: 0 .5em 0 var(--button-shadow-color), 0 .6em .5em .1em var(--shadow);

                  }

                  body main form ul li{
                  width: 50%;
                  height: 50%;

                  grid-column-start: 1;
                  grid-column-end: -1;

                  grid-row-start: 1;
                  grid-row-end: -1;

                  position: relative;
                  }

                  body main form ul li:first-child{
                  transform: translateY(-150%);
                  }

                  body main form ul li:nth-child(2){
                  transform: translateX(170%) translateY(20%);
                  }

                  body main form ul li:nth-child(3){
                  transform: translateY(200%);
                  }

                  body main form ul li:nth-child(4){
                  transform: translateX(-170%) translateY(20%);
                  }

                  body main form ul li label{
                  display: block;
                  width: 100%;
                  height: 100%;

                  cursor: pointer;
                  }

                  body main form ul li label input[type="radio"]{
                  opacity: 0;
                  }



                  body main form ul::after{
                  content: "";
                  display: block;
                  background-color: rgb(113, 113, 113);
                  width: .4em;
                  height: 40%;
                  border-radius: .5em;

                  position:absolute;

                  /* left: calc(50% - .4em/2); */
                  /* top: -.5em; */

                  /* transform:rotate(0tern) translateX(0) translateY(0); */
                  transform:rotate(0deg) translatey(-2em) translateX(0);

                  /* transform-origin: bottom; */
                  transition: 2s;

                  box-shadow: 0 0 .3em black;
                  }

                  body main form ul:has(input[value="optie1"]:checked)::after{
                  /* transform:rotate(90deg) translateX(1em) translateY(-50%); */
                  transform:rotate(95deg) translatey(-1.9em) translateX(.1em);

                  }

                  body main form ul:has(input[value="optie2"]:checked)::after{
                  /* transform:rotate(180deg); */
                  transform:rotate(180deg) translatey(-1.9em) translateX(.1em);

                  }

                  body main form ul:has(input[value="optie3"]:checked)::after{
                  /* transform:rotate(270deg); */
                  transform:rotate(266deg) translatey(-1.9em) translateX(.1em);

                  }

                  body main form ul::before{
                  content: "";
                  display: block;
                  /* background-color: gray; */
                  width: 150%;
                  aspect-ratio: 1;
                  border-radius: 50%;

                  position:absolute;
                  top: -.8em;
                  z-index: -2;

                  background-image: repeating-conic-gradient(rgb(175, 175, 175) 50% 51%, gray 51% 60%) ;
                  box-shadow: 0 .3em 0 rgb(99, 99, 99) , 0 .5em .5em var(--shadow);
                  }

                  body main form ul li::after{
                  content: "";
                  width: 50%;
                  height: 50%;

                  border-radius: 50%;
                  color: black;
                  font-weight: bold;

                  text-align: center;

                  position: absolute;
                  left: 25%;
                  top: 25%;
                  z-index: -2;

                  cursor: pointer;
                  }

                  body main form ul li:first-child::after{
                  content: "uit";
                  top: 20%;
                  }

                  body main form ul li:nth-child(2)::after{
                  content: "1";
                  }

                  body main form ul li:nth-child(3)::after{
                  content: "2";
                  }

                  body main form ul li:nth-child(4)::after{
                  content: "3";
                  }



<img src="https://github.com/SundousKanaan/css-to-the-rescue-2223/blob/main/README-images/Draaiknop-v2.png?raw=true" height="300px" alt="Draaiknop versie 2">

---
Ik wil ook vissen als doelwitten maken met pixel art, zodat ik kan proberen om het schieteffect aan te passen. Ik heb een eerste schets gemaakt van mijn vis en vervolgens cijfers geschreven om mij te helpen bij het positioneren van mijn vierkanten.

Het was goed om te ontdekken dat ik de pixel art kon maken met slechts één HTML-element, dankzij de "box-shadow".

<img src="https://github.com/SundousKanaan/Radarpanel/blob/19ca18e24c4aaa9c4006f55b5cf565c4eddba8ba/README-images/pixel-art-1.jpg" height="300px" alt="mijn pixel vis schets">