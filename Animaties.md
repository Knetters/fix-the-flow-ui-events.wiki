## Introductie
Elke animatie is anders. Alle animaties hebben een bepaalde naam die past bij de actie die ze uitvoeren. Ze zijn ook genummerd. Ik laat de CSS van elke animatie zien omdat de JavaScript steeds het zelfde is maar dan met andere benaming en een ander eventlistener.

## 1. Click. Error:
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
Wanneer je op het element klikt wordt hij rood en beweegt het elementje. Dit lijk op een knop die een error geeft. Bijvoorbeeld bij een formulier wanneer je niet alles ingevuld hebt. De achtergrond kleur wordt rood, de rotatie veranderd en de schaal van het element veranderd ook in iedere keyframe. 

2. Mouseover. Spin:
```
a:nth-of-type(2) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.spin {
  animation-name: spin;
  animation-duration: .2s;
  animation-iteration-count: 1;
  background-color: rgb(233, 214, 70) !important;
}

@keyframes spin {
  100% {
    transform: rotate(360deg);
  }
}
```

Dit element spint wanneer je er met de muis overheen gaat. Dit kan je vergelijken met het :hover effect van CSS. Wanneer het element animeert draait hij een volle 360 graden en wordt hij geel.