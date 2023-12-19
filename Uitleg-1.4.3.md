## HTML## 

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UI Events</title>
    <link rel="stylesheet" href="./assets/style/style.css">
    <script src="./assets/script/main.js" defer></script>
  </head>
  <body>
    <section>
      <a href="#frontend">Frontend</a>
      <a href="#design">Design</a>
      <a href="#and">&</a>
      <a href="#development">Development</a>
      <a href="#sprint-5" id="rareButton">Sprint 5</a>
      <a href="#fix">Fix</a>
      <a href="#the">The</a>
      <a href="#flow">Flow</a>
      <a href="#user" id="user">User</a>
      <a href="#interface">Interface</a>
      <a href="#events">Events</a>
      <a href="#interaction">Interaction</a>
      <a href="#user-flow">User flow</a>
      <a href="#wireflow" id="longpress">Wireflow</a>
      <a href="#feedback">Feedback</a>
      <a href="#feedforward">Feedforward</a>
      <a href="#labels">Labels</a>
      <a href="#states">States</a>
      <a href="#navigation">Navigation</a>
      <a href="#code">Code</a>
    </section>
  </body>
</html>
```
## CSS
```CSS
/* Basic style */
:root {
  --primary: #fff;
  --secondary: #050840;
  --highlight-primary: #7ce7c9;
  --highlight-secondary: #9d7beb;
  --radius: 0.5rem;
  --pill: 2rem;
  --line: 0.1rem;
}
* {
  box-sizing: border-box;
}
body {
  margin: 2rem;
  padding: 0;
  font-family: 'Open Sans', sans-serif;
  font-size: 2rem;
  background: var(--secondary);
}
section {
  max-width: 90vw;
}
a {
  display: inline-block;
  margin: 0.2em;
  padding: 0.4em 0.8em;
  background: var(--secondary);
  color: var(--highlight-primary);
  border: var(--line) solid var(--highlight-primary);
  border-radius: var(--pill);
  font-weight: normal;
  text-decoration: none;
}
a:hover {
  color: var(--primary);
  border-color: var(--primary);
}

a.clicked{
  color: var(--secondary);
}

section a.clicked {
  background-color: var(--highlight-secondary); /* Kleur na klik */
}

section a.dbclicked {
  background-color: red;
}

/* UI Event Classes */

/* Jump animation on the interaction link */
a:nth-of-type(12) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.jump {
  animation-name: jump;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes jump {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  10% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  30% {
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(10deg);
  }
  50% {
    transform: scale(1.05, 0.95) translateY(0);
  }
  57% {
    transform: scale(1, 1) translateY(-0.5rem) rotate(-2deg);
  }
  64% {
    transform: scale(1, 1) translateY(0);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}


.grow {
  transform: scale(1.1); 
  transition: transform 0.3s ease; 
}
```
## JAVASCRIPT
```JAVASCRIPT
let interaction = document.querySelector('a:nth-of-type(12)')

interaction.addEventListener('click', jumpHandler)
interaction.addEventListener('animationend', jumpHandler)

function jumpHandler() {
  interaction.classList.toggle('jump')
}

document.querySelectorAll('section a').forEach(function(link) {
  //queryselectorall betekend dat die alles selecteerd, ('section a') betekend dus dat die alle section a's selecteerd
  //for elke a add je een functie
  link.addEventListener('click', function() {
    //die functie is een click functie en wat doet de functie
  // wanneer de functie click is toggle de class clicked in css
    link.classList.toggle('clicked');
  });
});

document.querySelectorAll('section a').forEach(function(link) {
  //hier precies hetzelfde als boven maar dan de dblclick functie
  link.addEventListener('dblclick', function() {
    link.classList.toggle('dbclicked');
  });
});

// Dit is een JavaScript-functie met de naam random_bg_color die een willekeurige RGB-kleur genereert.
function random_bg_color() {
  // Declareren van variabelen x, y en z om de RGB-componenten op te slaan.
  var x = Math.floor(Math.random() * 256); // Willekeurig getal voor de rode component.
  var y = Math.floor(Math.random() * 256); // Willekeurig getal voor de groene component.
  var z = Math.floor(Math.random() * 256); // Willekeurig getal voor de blauwe component.

  // Een string genereren in de vorm "rgb(x, y, z)" om de RGB-kleur te vertegenwoordigen.
  var rgbColorString = "rgb(" + x + "," + y + "," + z + ")";

  // De resulterende RGB-kleurstring returnen.
  return rgbColorString;
}

// Dus, kort samengevat, deze functie geeft elke keer dat deze wordt opgeroepen een willekeurige RGB-kleur terug in de vorm van een string.
// Deze kleur kan dan bijvoorbeeld worden gebruikt om de achtergrondkleur van een element op een webpagina te wijzigen.


document.querySelectorAll('section a').forEach(function(link) {
  //dan adden we weer een queryselectorall
  link.addEventListener('keydown', function() {
    //keydown functie adden
    link.style.backgroundColor = random_bg_color();
    //met deze zorg je ervoor dat de achtergrond van button de een random_bg_color die ik zojuist hierboven heb gemaakt
  });
});

var mouseoverGrow = document.querySelector('#user');

mouseoverGrow.addEventListener('mouseover', function () {
  // Voeg de klasse 'grow' toe die de animatie activeert vanuit de CSS
  mouseoverGrow.classList.add('grow');

  // Stel een timer in om de klasse 'grow' na 500 milliseconden te verwijderen
  setTimeout(function () {
    mouseoverGrow.classList.remove('grow');
  }, 500); 
});

  // Voeg een click event listener toe aan de "rareButton"
  var rareButton = document.querySelector('#rareButton');
  rareButton.addEventListener('click', function() {
    // Roep de rare functie aan wanneer er op de knop wordt geklikt
    voerRareFunctieUit();
  });

  // Definieer de rare functie
  function voerRareFunctieUit() {
    // Voeg tekst toe aan de pagina
    var tekstElement = document.createElement('div');
    tekstElement.textContent = '🤪 Iets raars gebeurt! 🤪';

    // Voeg het tekstelement toe aan de body
    document.body.appendChild(tekstElement);

    // Laat de tekst op een willekeurige manier bewegen
    var bewegingX = Math.random() * 50 - 25; // Willekeurige horizontale beweging tussen -25 en 25 pixels
    var bewegingY = Math.random() * 50 - 25; // Willekeurige verticale beweging tussen -25 en 25 pixels

    tekstElement.style.transform = 'translate(' + bewegingX + 'px, ' + bewegingY + 'px)';

    // Voeg wat extra gekkigheid toe
    setTimeout(function() {
      document.body.removeChild(tekstElement); // Verwijder de tekst na een paar seconden
    }, 2000); 
  }


//uitleggen 1.4.3
```
