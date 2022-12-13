## Introductie
Een oefening in ui-events waarin je experimenteert met muis, keyboard, touch én apparaat interactie en de afhandeling daarvan doormiddel van javascript. Deze deeltaak hoort bij sprint 5 Fix the Flow. Dit is een deeltaak die je individueel uitvoert en waarmee je een checkpoint bij je docent haalt.

## Analyseren
Ik hbe eerst uitgezocht welke eventListeners er allemaal waren. Het blijkt een hoop. Om een goed overzicht te krijgen heb ik op het internet een lijst opgezocht waarmee ik verder ben gaan werken. Ik heb een combinatie van klikken, scrollen en vegen.  

## Ontwerpen
Het was nog een taak om alle knoppen te animeren. Je moet ook bedenken hoe je wil dat de animatie gaat en hoe de animatie reageert op de eventListener. Ik heb Tien schetsen gemaakt voor de animaties. Ik zal de schetsen met de code uitleggen op de [animaties](https://github.com/Knetters/fix-the-flow-ui-events/wiki/Animaties) pagina. De schetsen zijn [hier](https://github.com/Knetters/fix-the-flow-ui-events/wiki/Schetsen) te vinden.

## Bouwen
Het bouwen was leuk. Het is handig om te zien wat je met javascript allemaal kan doen. In de plaats van rekenen in de console heb je nu invloed op het gedrag van de web-pagina. 

Al mijn interacties hebben de zelfde opbouw. Die zien er als volgt uit:

### Javascript
```
let clickInteraction = document.querySelector('a:nth-of-type(1)')

clickInteraction.addEventListener('click', errorHandler)
clickInteraction.addEventListener('animationend', errorHandler)

function errorHandler() {
  clickInteraction.classList.toggle('error')
}
```
### CSS
```
a:nth-of-type(1) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.error {
  animation-name: error;
  animation-timing-function: cubic-bezier(.17,.89,1,.71);
  animation-duration: .2s;
  animation-iteration-count: 1;
  background-color: rgb(234, 49, 49) !important;
  color: white !important;
}

@keyframes error {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  10% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  30% {
    transform: scale(1, 1) translateY(1rem) rotate(10deg);
  }
  60% {
    transform: scale(1, 1) translateY(-1rem) rotate(-5deg);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```

Je toggelt in javascript de class met een animatie er in. Daardoor kan je met CSS iets laten bewegen doormiddel van een JavaScript functie.