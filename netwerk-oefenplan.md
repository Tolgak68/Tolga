# Oefenplan netwerk (de CodePen met Sanne)

Dit bestand is alleen voor jezelf om te oefenen. Je hoeft het niet te committen.

De pen met Sanne: https://codepen.io/editor/Tolga-Kece/pen/01a21204-c2b8-7844-b08c-2540082b0189

**Zo werk je:** maak een **nieuwe, lege pen** en typ alles zelf. Niet kopiëren en plakken. Doe één stap tegelijk. Elke stap heeft vier delen:

1. **Typ:** de code die je toevoegt.
2. **Je ziet:** wat er in de preview moet gebeuren.
3. **Eerst raden, dan proberen:** één dingetje dat je verandert. Bedenk eerst wat er gaat gebeuren en probeer het pas daarna.
4. **Zo werkt het:** de uitleg in één of twee zinnen.

Klopt je preview niet? Kijk dan pas naar de pen van Sanne.

---

## De keuze

Je gebruikt **de kettingtechniek van Sanne**. Elk bolletje hangt aan het vorige, dus je takken kunnen krom lopen en later zachtjes bewegen zonder dat de lijnen loslaten. Dat past bij je idee van een organisch netwerk zoals Obsidian.

Je past de techniek op vijf punten aan voor je site. Hoe, dat staat in stap 10 tot en met 16:
- een lijst in plaats van div's;
- kleine bolletjes met de naam eronder;
- de tekst staat recht;
- op de telefoon een gewone lijst;
- de kaartjes openen met een popover.

**Let op:** je huidige HTML met `section`, `h2` en losse kaartjes gaat dus om. Je teksten blijven, maar ze komen in de popovers.

Stap 1 tot en met 9 leren je de techniek van Sanne. Stap 10 tot en met 16 maken er jouw versie van.

---

## Stap 0. Je geheime hulpmiddel

Zet dit tijdens het oefenen helemaal onderaan je CSS:

```css
div {
  outline: 1px solid lime;
}
```

**Zo werkt het:** elke tak is een onzichtbare doos. Met `outline` zie je die doos ineens. Zo zie je waar hij staat en hoe hij draait. Weghalen doe je pas als alles klaar is.

---

## Stap 1. Het midden, dat ben jij

**Typ** in de HTML:

```html
<center></center>
```

en in de CSS:

```css
body {
  margin: 0;
  min-height: 100dvh;
  display: grid;
  place-items: center;
}

center {
  position: relative;
  width: 3em;
  height: 3em;
  background-color: blue;
  border-radius: 50%;
}
```

**Je ziet:** een blauw rondje midden op het scherm.

**Eerst raden, dan proberen:** wat gebeurt er als je `place-items: center` weghaalt?

**Zo werkt het:**
- `display: grid` met `place-items: center` zet alles in het midden van de pagina.
- `min-height: 100dvh` maakt de body zo hoog als het scherm, zodat het ook verticaal in het midden staat.
- `border-radius: 50%` maakt van het vierkant een rondje.
- `position: relative` is belangrijk voor stap 2. Het betekent: "mijn kinderen meten vanaf mij".

---

## Stap 2. Eén tak

**Typ** in de HTML een `div` binnen de `center`:

```html
<center>
  <div></div>
</center>
```

en in de CSS:

```css
div {
  position: absolute;
  top: 0;
  left: 100%;
  width: 5em;
  height: 3em;
}
```

**Je ziet:** door je outline uit stap 0 zie je een groene doos die precies rechts naast het blauwe rondje begint.

**Eerst raden, dan proberen:** zet `left: 100%` eens op `left: 0`. Waar staat de doos nu?

**Zo werkt het:**
- `position: absolute` haalt de doos uit de normale volgorde. Hij gaat staan waar jij zegt, gemeten vanaf de ouder met `position: relative`. Dat is je `center`.
- `left: 100%` betekent: begin aan het einde van je ouder, dus aan de rechterkant.
- `top: 0` en `height: 3em` zorgen dat de doos even hoog is als het rondje en er recht naast staat.

---

## Stap 3. Het bolletje aan het eind

**Typ** een `button` in de div:

```html
<div>
  <button>1</button>
</div>
```

en zet dit erbij in je `div`-regel in de CSS:

```css
  display: flex;
  justify-content: end;

  button {
    width: 3em;
    height: 3em;
    border-radius: 50%;
    background-color: black;
    border: none;
    font: inherit;
    color: white;
    cursor: pointer;
  }
```

**Je ziet:** een zwart bolletje aan het rechtereind van de tak.

**Eerst raden, dan proberen:** maak er `justify-content: start` van. Waar gaat het bolletje heen?

**Zo werkt het:**
- Met `display: flex` en `justify-content: end` duw je het bolletje naar het einde van de doos.
- De `button {}` staat **binnen** de `div {}`. Dat heet **CSS nesting**. Het betekent hetzelfde als `div button {}`, dus "elke button in een div".
- Het bolletje is een `button` omdat je er later op moet kunnen klikken. Een button werkt ook met het toetsenbord, een div niet.

---

## Stap 4. Het streepje

**Typ** in je `div`-regel:

```css
  background-image:
    linear-gradient(
      transparent calc(50% - .1em),
      red 0 calc(50% + .1em),
      transparent 0
    );
```

**Je ziet:** een rode lijn van het blauwe rondje naar het zwarte bolletje.

**Eerst raden, dan proberen:** verander beide `.1em` in `.5em`. Wat gebeurt er met de lijn?

**Zo werkt het:**
- Dit is precies de **harde lijn** uit het gradients-practicum.
- De gradient loopt van boven naar beneden. Bovenaan is hij doorzichtig, dan komt er een rood stukje van 0.2em hoog precies in het midden, en daarna is hij weer doorzichtig.
- `red 0` betekent: begin met rood op de plek waar de vorige kleur stopte. Zo krijg je een scherpe rand.
- Sanne schreef `#0f00` in plaats van `transparent`. Dat is groen met 0 dekking, dus ook gewoon doorzichtig.

---

## Stap 5. Draaien (het belangrijkste trucje)

**Typ** eerst alleen dit in je `div`-regel:

```css
  rotate: 60deg;
```

**Je ziet:** de tak draait, maar **om zijn eigen midden**. Hij zweeft los van het blauwe rondje. Dat is fout.

Zet er daarna dit bij:

```css
  transform-origin: -1.5em center;
```

**Je ziet:** nu draait de tak om het midden van het blauwe rondje. Hij wijst schuin naar rechtsonder en blijft er goed aan vastzitten.

**Eerst raden, dan proberen:** probeer `0deg`, `90deg`, `180deg` en `-90deg`. Welke kant wijst de tak op?

**Zo werkt het:**
- `transform-origin` is het **draaipunt**, zoals het pootje van een passer.
- `-1.5em` betekent: 1.5em **links** van de rand van de doos. Daar zit precies het midden van het rondje, want het rondje is 3em breed en de helft daarvan is 1.5em.
- `center` betekent: verticaal in het midden.
- **Richting:** `0deg` wijst naar rechts. Positief draait met de klok mee, dus `90deg` wijst naar beneden. Negatief draait tegen de klok in.
- **Let op:** maak je het bolletje groter, bijvoorbeeld 4em, dan moet de `-1.5em` mee veranderen naar `-2em`. Die waarde is altijd de helft van de bolletjesmaat.

---

## Stap 6. Een tak aan een tak

**Typ** een nieuwe `div` binnen de eerste `div`, onder de button:

```html
<div>
  <button>1</button>
  <div>
    <button>2</button>
  </div>
</div>
```

**Je ziet:** de tweede tak begint bij bolletje 1 en buigt nog verder door.

**Eerst raden, dan proberen:** de tweede div krijgt via je CSS ook `rotate: 60deg`. Staat hij dan op 60 graden, net als de eerste, of op 120 graden? Kijk goed. Zet daarna `rotate` op `20deg` en kijk weer.

**Zo werkt het:**
- Je CSS-regel `div {}` geldt voor **elke** div. Daarom werkt de tweede tak precies hetzelfde: begin aan het einde van je ouder en draai om het midden van het bolletje van je ouder.
- Een kind draait **mee met zijn ouder**. De hoeken tellen dus op. Draait de ouder 60 graden en het kind 20 graden, dan staat het kind op 80 graden.
- Dat is waarom het eruitziet als een groeiende tak. Elke stap buigt een klein beetje verder.

---

## Stap 7. Elke tak zijn eigen hoek

Nu krijgen alle takken dezelfde hoek. Dat wil je niet. Daarom zet je de hoek **in de HTML**.

**Typ** in de HTML:

```html
<div style="--draaien: 60deg;">
  <button>1</button>
  <div style="--draaien: 20deg;">
    <button>2</button>
  </div>
</div>
```

en verander in de CSS de rotate-regel in:

```css
  rotate: var(--draaien);
```

**Je ziet:** de eerste tak gaat naar rechtsonder en de tweede buigt nog 20 graden verder.

**Eerst raden, dan proberen:** maak een tweede hoofdtak naast de eerste, met `--draaien: 120deg;`. Waar komt hij uit?

**Zo werkt het:**
- `--draaien` is een **custom property**, net als `--rood` in het gradients-practicum.
- Nu zet je hem op de div zelf met `style="..."`. Zo heeft elke tak zijn eigen waarde, en gebruikt de CSS hem met `var(--draaien)`.
- De CSS zegt dus: "draai zoveel als jouw eigen etiket zegt".

---

## Stap 8. Anders op een groot scherm (responsive)

Op een telefoon is weinig ruimte, op een laptop veel. Daarom gaf Sanne elke tak **drie hoeken**: s (small), m (medium) en l (large).

**Typ** in de HTML:

```html
<div style="--draaien-s: 60deg; --draaien-m: 45deg; --draaien-l: 30deg;">
```

en in je `div`-regel in de CSS:

```css
  width: 5em;
  rotate: var(--draaien-s);

  @media (width > 40em) {
    width: 8em;
    rotate: var(--draaien-m);
  }

  @media (width > 60em) {
    width: 12em;
    rotate: var(--draaien-l);
  }
```

**Je ziet:** maak het preview-scherm breder en smaller. De takken worden langer en de hoeken veranderen.

**Eerst raden, dan proberen:** wat gebeurt er als je in de HTML `--draaien-m` vergeet en je scherm breder is dan 40em?

**Zo werkt het:**
- Een **media query** zegt: als het scherm breder is dan 40em, gebruik dan deze regels. Dat ken je uit werkgroep 4.
- Op een breed scherm worden de takken langer (`width`), zodat het netwerk de ruimte vult.
- Sanne zette de `@media` **binnen** de `div {}`. Dat is weer nesting, en het werkt hetzelfde als een losse media query.
- Sanne heeft de width en de rotate in twee aparte media query's gezet. Ik heb ze hier samengevoegd, maar het werkt allebei.

---

## Stap 9. De echte test: uit je hoofd

Maak een **nieuwe lege pen** en bouw zonder te kijken:
- het blauwe midden;
- twee hoofdtakken met elk twee bolletjes, zoals in de pen van Sanne;
- een eigen hoek per tak via `style`.

Lukt het? Dan snap je het. Lukt een stukje niet? Kijk alleen bij die ene stap terug.

### Kun je dit uitleggen in je eigen woorden?

- Waarom staat er `position: relative` op het midden?
- Wat doet `left: 100%`?
- Waarom is het `-1.5em` en niet `-3em`?
- Waarom tellen de hoeken op?
- Waarom staan de hoeken in de HTML en niet in de CSS?
- Waarom is het bolletje een `button`?

---

## Naar je site: de problemen en hoe je ze oplost

Ik heb dit getest in een losse proefpagina met al je takken en bolletjes, op 1440, 1024 en telefoonbreedte. Het netwerk werkte, de tekst stond recht en op de telefoon werd het een nette lijst. De popover heb ik **niet** kunnen doorklikken. Die is standaard HTML, maar test hem zelf.

| Probleem | Oplossing |
|---|---|
| Lange namen passen niet in een bolletje | Het bolletje wordt een **klein rondje** van 1.5em. De naam staat **eronder** in een `span` met `position: absolute`, zodat de naam het bolletje niet breder maakt. |
| De tekst draait scheef mee | Elke `li` krijgt ook `--totaal`: de hoek waarin hij **in totaal** staat. De button draait dat terug met `rotate: calc(-1 * var(--totaal))`. |
| `<center>` is oude HTML | Gebruik `<div class="ik">`. |
| Div's zeggen niks | Gebruik een **lijst in een lijst**: `li` in `ol` in `li`. Getest: de techniek van Sanne werkt daar ook mee. |
| Het netwerk neemt geen ruimte in | Een vak eromheen met `min-height: 100dvh` en `display: grid; place-items: center`. |
| Op een telefoon past het netwerk niet | Het netwerk komt pas vanaf 60em, met een media query. Daaronder zie je een gewone lijst met inspringen. Daardoor heb je maar **één** set hoeken nodig, dus geen `-s`, `-m` en `-l`. |
| De lijn loopt door de namen heen | Geef de `span` dezelfde achtergrondkleur als je pagina, of kies de hoeken zo dat de namen vrij liggen. |
| Takken liggen over elkaar | Schets eerst op papier met een geodriehoek. Vijf takken over 360 graden: hoeveel graden zit ertussen? |
| Waar laat je de lange teksten? | In een **popover**: klik op een bolletje en het kaartje schuift van onderen omhoog. Dat koos je zelf in je schetsen van ronde 3. |
| Het slot | Een bolletje met een stippelrand. De popover zegt dat het nog op slot zit. |
| Iemand gebruikt het toetsenbord | Een `button` werkt al met Tab en Enter. Geef hem een duidelijke `:focus-visible`-rand. |
| Licht en donker | Gebruik je eigen custom properties, zoals `--paars` en `--achtergrond`, in plaats van vaste kleuren. |
| Bewegen is voor sommige mensen naar | Zet het bewegen uit met `@media (prefers-reduced-motion: reduce)`. |

---

## Stap 10. Van div's naar een lijst

Bouw verder in je oefenpen. **Verander** je HTML:
- `<center>` wordt `<div class="ik">`;
- elke `div` wordt een `li`;
- om de kinderen van een `li` komt een `ol`.

```html
<div class="ik">
  <button></button>
  <ol>
    <li style="--draaien: 60deg;">
      <button></button>
      <ol>
        <li style="--draaien: 20deg;"><button></button></li>
      </ol>
    </li>
  </ol>
</div>
```

In je CSS wordt `center` nu `.ik` en wordt `div` nu `li`. Zet er dit bij:

```css
ol {
  list-style: none;
  margin: 0;
  padding: 0;
}
```

**Je ziet:** precies hetzelfde als eerst.

**Eerst raden, dan proberen:** haal `padding: 0` weg. Wat gebeurt er met je bolletjes?

**Zo werkt het:**
- Een `li` met `position: absolute` meet vanaf de dichtstbijzijnde ouder die zelf een position heeft. De `ol` heeft geen position, dus de `li` slaat hem over en meet gewoon vanaf de `li` erboven. Daarom werkt het hetzelfde als met div's.
- De `ol` staat wel naast de button in de flex van de `li`. Heeft hij padding, dan neemt hij ruimte in en duwt hij het bolletje van het eind van de lijn af. Daarom zet je alles op 0.

---

## Stap 11. Klein bolletje, naam eronder

**Verander** de button-maat naar `1.5em` en de hoogte van de `li` ook naar `1.5em`. Zet de naam in een `span`:

```html
<button><span>GTA 6</span></button>
```

```css
button {
  position: relative;
}

button span {
  position: absolute;
  top: 100%;
  left: 50%;
  translate: -50% .2em;
  white-space: nowrap;
}
```

**Je ziet:** nu draaien je takken los van de bolletjes. Dat klopt nog niet.

**Eerst raden, dan proberen:** welk getal moet je in `transform-origin` veranderen? Tip: wat is de helft van 1.5em?

**Zo werkt het:**
- Door `position: absolute` telt de naam niet mee voor de breedte van het bolletje. Het bolletje blijft dus rond en klein.
- `top: 100%` zet de naam onder het bolletje, en `left: 50%` met `translate: -50%` zet hem precies in het midden.
- Het draaipunt is altijd de helft van de bolletjesmaat, dus nu `-.75em`.

---

## Stap 12. De tekst recht zetten

Je namen staan nu scheef. Geef elke `li` een tweede getal, **`--totaal`**: de hoek waarin hij in totaal staat.

De regel is: **totaal = totaal van de ouder + eigen draaien**.

```html
<li style="--draaien: 60deg; --totaal: 60deg;">
  ...
  <li style="--draaien: 20deg; --totaal: 80deg;">
```

```css
li > button {
  rotate: calc(-1 * var(--totaal));
}
```

**Je ziet:** alle namen staan recht, hoe de tak ook draait.

**Eerst raden, dan proberen:** vul bij één bolletje expres een verkeerd totaal in. Hoe zie je dat?

**Zo werkt het:** de button draait mee met alle takken erboven. Draai je hem precies het totaal terug, dan staat hij weer recht. Omdat het bolletje rond is, zie je dat alleen aan de naam.

---

## Stap 13. Telefoon: gewoon een lijst

**Zet** alle netwerk-CSS in één media query:

```css
@media (width > 60em) {
  /* hier alles van het netwerk */
}
```

Daarbuiten zet je alleen:

```css
li {
  padding-left: 1em;
}
```

Zet in de media query bij je `li` ook `padding: 0`, anders worden je takken in het netwerk 1em langer.

**Je ziet:** maak je preview smal. Het netwerk wordt een lijst met inspringen. Maak hem breed en het netwerk komt terug.

**Eerst raden, dan proberen:** waarom heb je nu geen `--draaien-s`, `-m` en `-l` meer nodig?

**Zo werkt het:** op een telefoon is een netwerk te klein om te gebruiken. De lijst is dezelfde HTML, alleen zonder de netwerk-CSS. Een schermlezer leest ook gewoon die lijst voor.

---

## Stap 14. Ruimte en vijf takken

**Zet** om je `.ik` een vak:

```html
<main class="netwerk">
  <div class="ik">...</div>
</main>
```

```css
.netwerk {
  display: grid;
  place-items: center;
  min-height: 100dvh;
}
```

Maak nu **vijf takken** met jouw namen: Gamen, De gym, Ondernemen, School en Hoe ik denk. Reken zelf de hoeken uit. Schets eerst op papier.

**Je ziet:** je netwerk staat in het midden, en de rest van de pagina begint pas eronder.

**Zo werkt het:** alles in het netwerk is `absolute` en neemt dus geen ruimte in. Het vak `.netwerk` neemt die ruimte wel, zodat je footer niet over je netwerk heen valt.

---

## Stap 15. Klikken: het kaartje opent

**Typ** bij een bolletje:

```html
<li style="--draaien: 20deg; --totaal: 80deg;">
  <button popovertarget="gta6"><span>GTA 6</span></button>
  <div popover id="gta6">
    <h3>GTA 6</h3>
    <p>Ik wacht al jaren op deze game...</p>
  </div>
</li>
```

**Je ziet:** klik op het bolletje en je kaartje verschijnt. Klik ernaast of druk op Escape en het gaat weer dicht.

**Eerst raden, dan proberen:** wat gebeurt er als het `id` en de `popovertarget` niet hetzelfde zijn?

**Zo werkt het:**
- `popovertarget` zegt welk kaartje open moet. Het moet hetzelfde zijn als het `id` van het kaartje.
- Dit is gewone HTML, zonder JavaScript.
- Wil je dat het kaartje van onderen omhoog schuift, zoals in je schets? Dat doe je met CSS op `[popover]`. Zoek uit hoe je het onderaan het scherm zet.

---

## Stap 16. Later: zachtjes bewegen

Dit doe je pas als alles staat. Je kent het uit het gradients-practicum, oefening 3:

```css
@property --zwaai {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

@keyframes zwaaien {
  from { --zwaai: -3deg; }
  to { --zwaai: 3deg; }
}
```

Op de `li` wordt het dan `rotate: calc(var(--draaien) + var(--zwaai))` met een animation die heen en weer gaat.

**Let op:**
- Zet `inherits: false`, anders zwaaien alle kinderen dubbel mee.
- Zet het bewegen uit voor mensen die dat willen, met `@media (prefers-reduced-motion: reduce)`.
- Tijdens het zwaaien staan de namen een heel klein beetje scheef. Dat valt bij 3 graden bijna niet op.

---

## De volledige code van de pen (om te vergelijken)

HTML (binnen de `body`):

```html
<center>
  <!-- ol met li is mooier ipv div-jes- maar dan moet je met anchor positioning aan de slag -->
  <div style="--draaien-s:60deg; --draaien-m:45deg; --draaien-l:30deg;">
    <button>1</button>

    <div style="--draaien-s:20deg; --draaien-m:20deg; --draaien-l:20deg;">
      <button>1</button>

      <div style="--draaien-s:-20deg; --draaien-m:-20deg; --draaien-l:-20deg;">
        <button>1</button>

      </div>
    </div>
  </div>

  <div style="--draaien-s:120deg; --draaien-m:160deg; --draaien-l:180deg;">
    <button>1</button>

    <div style="--draaien-s:20deg; --draaien-m:20deg; --draaien-l:0deg;">
      <button>1</button>

      <div style="--draaien-s:-20deg; --draaien-m:-20deg; --draaien-l:-0deg;">
        <button>1</button>

      </div>
    </div>
  </div>
</center>
```

CSS:

```css
body {
  margin:0;
  min-height:100dvh;
  display: grid;
  place-items:center;
}

center {
  position: relative;
  width:3em;
  height:3em;

  background-color: blue;
  border-radius: 50%;
}

/* stap/ontwikkeling/skill */
div {
  /* de div aan het eind van zijn parent te plaatsen */
  position:absolute;
  top:0;
  left:100%;
  /* maat */
  width:5em;
  height:3em;

  @media (width > 40em) {
    width:8em;
  }

  @media (width > 60em) {
    width:12em;
  }

  /* draaien -1.5em center */
  transform-origin: -1.5em center;
  /* draaien - de hoek is de angle in de html */
  rotate:var(--draaien-s);

  @media (width > 40em) {
    rotate:var(--draaien-m);
  }

  @media (width > 60em) {
    rotate:var(--draaien-l);
  }

  /* om de button aan het einde te zetten */
  display:flex;
  justify-content: end;

  /* een achtergrond voor het streepje */
  background-image:
    linear-gradient(
      #0f00 calc(50% - .1em),
      red 0 calc(50% + .1em),
      #0f00 0
    );

  button {
    width:3em;
    height:3em;

    border-radius: 50%;
    background-color: black;
    border:none;

    font:inherit;
    color:white;

    cursor:pointer;
  }
}
```

Script.js is leeg. Het netwerk is alleen HTML en CSS.
