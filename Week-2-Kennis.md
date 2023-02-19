# Gast presentatie
 Gast naam: [Kilian Valkhof](https://kilianvalkhof.com/)

"Minder kracht gebruiken"

***

# Custom toggels

      html:
            <label>
                  <input type="checkbox">
                  My name
            </label>
      css:
            input{style}
            input::before{style}

            input:checked{style}
            input:checked::before{style}

<img src="https://img.freepik.com/premium-vector/toggle-switch-buttons-off-icon-with-green-yes-check-mark-symbol-switcher-slider-button-set_248162-1166.jpg" width="350" alt="toggel buttons">


<br> **Note:** 

      css:
            appearance:none;


Beteken voor de browser "Ik ga dit stylen"

# Los notities

            input:focus{
                        outline:none; /* no! */
                        outline-color:transparent; /* beter! */
            }

<br>

            input:focus-visible{
                        outline: 2px solid blue;
                        outline-offset: 2px;
            }

<br>

***

    <datalist> met <option> list
<br> [Codepen.io/killian/pen/vYpjgoZ](https://codepen.io/Kilian/pen/vYpjgoZ)

***

## Color peker

            /* Tegen de browser: mijn element in is in de dark mode*/
            input{
                 color-scheme:dark;
            }

***

## Complex page transitions

            html{
                scroll-behavior:smooth;
            }

            /* styles to apply if the user's settings are set to reduced motion */

            @media (prefers-reduced-motion){
                 html{
                    scroll-behavior:smooth;
                 }
            }
<br>

            /* Er blijft een spatie tussen de paginakop en de target */
            scroll-margin-top:2em;

***

            :target{
                outline:1em solid red;
                transition: 1s ease-in-out outline;
                /* de transition gaat alleen werken met de outline  */
            }

***

## Carousels

            scroll-snap-*

<br>

            .vader{
                scroll-snap-type: x mandatory;
            }
            .kind{
                scroll-snap-align: start;
            }

***
## loeding

            <img src=" " loeding="lazy" alt="">

            /* loeding="lazy" De browser bepaalt het juiste moment om de afbeeldingen te laden. */
            /* Wanneer het wordt gebruikt op afbeeldingen die niet belangrijk zijn om direct te verschijnen,
               wordt de site sneller geladen en geopend. */

***

## download attribuut

            <a herf=" xxxx.pdf " download>
            /* Het download attribuut geeft aan dat het doel (het bestand gespecificeerd in het hrefattribuut)
               zal worden gedownload wanneer een gebruiker op de hyperlink klikt.


***

## <details>

        <details>
            <summary> a </summary>
            <p> b </p>
        </details>




codepen link: (https://codepen.io/Sundous/pen/vYzNPPy)

::marker: (https://developer.mozilla.org/en-US/docs/Web/CSS/::marker)

*** 

## <dialog>

Zit in de top layer

