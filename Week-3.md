Mijn radar heeft een soort van 3D-vorm, maar het is geen 3D-model. Ik heb het gemaakt met behulp van clip-path. Mijn knoppen zijn een beetje saai, dus ik kreeg het idee om de radar opnieuw te maken met echte 3D-code.

## Proberen

Ik heb geprobeerd om eerst een kleine doos te maken, voordat ik aan mijn grote radar begin. [codepen test box 1](https://codepen.io/Sundous/pen/NWLdEjE)

Vervolgens heb ik geprobeerd om een doos aan de binnenkant te hebben voor mijn radar. [codepen test radar](https://codepen.io/Sundous/pen/wvEdQzr)

Ik vond het leuk, dus ben ik begonnen met mijn radar.

---

Voor mijn knoppen wilde ik druk-effect hebben, dus moest ik een extra doos hebben om een nep-oppervlak te hebben waarop mijn knoppen konden bewegen.

Mijn div is de 3d ruimte voor mijn panel en de ul is de nep-oppervlak.
 
            <div>
                <ul>
                    <li>
                        <label>
                            <input type="checkbox" id="powerKnop">
                        </label>
                        <div></div>
                        <div></div>
                        <div></div>
                    </li>
                    <li>
                        <label>
                            <input type="checkbox" id="powerOn">
                        </label>
                        <div></div>
                        <div></div>
                        <div></div>
                    </li>
                    <li>
                        <label>
                            <input type="checkbox" id="nodeKnop">
                        </label>
                        <div></div>
                        <div></div>
                        <div></div>
                    </li>
                    <li>
                        <label>
                            <input type="checkbox" id="modeKnop">
                        </label>
                        <div></div>
                        <div></div>
                        <div></div>
                    </li>
                    <li>
                        <label>
                            <input type="checkbox" id="lichtKnop">
                        </label>
                        <div></div>
                        <div></div>
                        <div></div>
                    </li>
                </ul>
            </div>

<img src="https://github.com/SundousKanaan/Radarpanel/blob/b3f509b1918aad4a5e6ba34c1ebaaa8f4dcb351b/README-images/deknoppen.png" width="600px" alt="de knoppen panel">

---

## CSS gradient

In de eerste versie heb ik mijn radar eerst in losse stukjes gemaakt (een header voor de bovenkant, header::after & ::before voor de stukken naast mijn radarscherm en de main voor de onderkant enzovoort).

Nu heb ik de rechter- en linkerkant van mijn radar gemaakt met een gradient en het werkt prima. Ook heb ik de repeating gradient aangepast op mijn bovenkant.

---

## Animeren

Ik heb de animatie van de bubbels nogmaals aangepast met hun paden.

Voor mijn vissen heb ik de 3D-transform gebruikt om tijdens de animatie een perspectief te hebben en ik vond het leuk. De vissen zelf zijn een gif van Google Foto's.

---

## Scroll

Ik heb een scroll-effect toegevoegd om de beweging van mijn radar mooier te maken. Ik had echter moeite om de juiste hoogte voor mijn body-element te vinden, zodat ik mijn achtergrondafbeelding goed kon aanpassen.

Ik heb geprobeerd om de hoogte aan te passen met behulp van (em, vh, en %), maar dat werkte niet. Daarna heb ik geprobeerd om via @media queries de hoogte van de body aan te passen voor verschillende schermformaten, maar dat was niet bevredigend.

Toen leerde ik over de "vw" (viewport width) eenheid, waarmee ik een mooie en consistente achtergrondafbeelding kon krijgen, ongeacht het schermformaat.

--- 

## Responsive

Het was moeilijk om de 3D-elementen responsief te maken, dus heb ik te veel @media queries gebruikt voor verschillende momenten om ervoor te zorgen dat mijn controlepaneel er meestal goed uitzag.
