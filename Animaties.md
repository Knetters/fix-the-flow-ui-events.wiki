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

## 2. Mouseover. Spin:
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

## 3. dblclick. Bounce:
```
a:nth-of-type(3) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.bounce {
  animation-name: bounce;
  animation-duration: .2s;
  animation-iteration-count: 1;
  background-color: rgb(70, 233, 122) !important;
}

@keyframes bounce {
  0% {
    transform: scale(1, 1);
  }
  25% {
    transform: scale(.5, 1);
  }
  50% {
    transform: scale(1, .5);
  }
  75% {
    transform: scale(.5, 1);
  }
  100% {
    transform: scale(1, 1);
  }
}
```

Deze animatie laat het element stuiteren wanneer je twee keer snel met de muis er op klikt. Dit komt doordat ik de ratio verander bij elke frame waardoor het een stuiter effect krijg. De kleur van het element veranderd ook naar goed zodat je een slijm effect krijgt.

## 4. Wheel. Disco dance:
```
a:nth-of-type(4) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.discoDance {
  animation-name: discoDance;
  animation-duration: .5s;
  animation-iteration-count: 6;
  background-color: rgb(70, 233, 122) !important;
}

@keyframes discoDance {
  0% {
    background-color: rgb(245, 51, 51);
    color: rgb(90, 90, 234);
    transform: rotate(2deg);
  }
  25% {
    background-color: rgb(90, 90, 234);
    color: rgb(246, 218, 35);
    transform: rotate(-2deg);
  }
  50% {
    background-color: rgb(76, 244, 76);
    color: rgb(239, 64, 239);
    transform: rotate(2deg);
  }
  75% {
    background-color: rgb(246, 218, 35);
    color: rgb(90, 90, 234);
    transform: rotate(-2deg);
  }
  100% {
    background-color: rgb(239, 64, 239);
    color: rgb(76, 244, 76);
    transform: rotate(2deg);
  }
}
```

Deze is leuk. Sommige zullen zeggen dat hij funky is. Het is een disco effect. Wanneer je met je muiswiel over het element beweegt krijg je een elemenje dat van kleur wisselt en op en neer sprinkt. Dit heb ik grdaan met de vijf keuframes die van kleur en rotatie wisselen. Dit wordt ook nog eens zes keer herhaald.

## 5. Mouseout. Niet weg gaan:
```
a:nth-of-type(5) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.nietWegGaan {
  animation-name: nietWegGaan;
  animation-duration: .15s;
  animation-iteration-count: 4;
}

@keyframes nietWegGaan {
  0% {
    background-color: rgb(255, 255, 255);
  }
}
```

Wanneer de muis weg gaat van het element wordt de animatie pas uitgevoerd. De achtergrond kleur van het element knippert wit om de gebruiker bijvoorbeeld te laten weten dat hij of zij nog niet klaar is met een onderdeel.

## 6. Keydown. Wiggle:
```
input {
  position: relative;
}

.wiggle {
  animation-name: wiggle;
  animation-duration: .2s;
  animation-iteration-count: 1;
  transform: scale(1, .1);

}

@keyframes wiggle {
  0% {
    transform: rotate(1deg)
  }
  50% {
    transform: rotate(-1deg);
  }
  100% {
    transform: rotate(1deg);
  }
}
```

Dit is iets anders dan de rest tot nu toe. Dit element is een input veld. Wanneer er een toets geresistreerd wordt gaat deze functie van start. Ik het een kleine wiggle als animatie. Dit heb ik met een hele kleine rotate gedaan waardoor het lijkt alsof het input veld de letters opvangt en moet balanceren.

## 7. Touchstart. Jumper:
```
a:nth-of-type(6) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.jumper {
  animation-name: jumper;
  animation-duration: .3s;
  animation-iteration-count: 2;
  background-color: rgb(209, 146, 222) !important;
}

@keyframes jumper {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  10% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  30% {
    transform: scale(1, 1) translateY(.2rem) rotate(5deg);
  }
  60% {
    transform: scale(1, 1) translateY(-1rem) rotate(-5deg);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```

We zijn nu aangekomt in het touch screen gedeelte van de eventlistners. Wanneer er het element wordt aangeraakt door een touch device zal de functie uitgevoed worden. De animatie is een kleine spring die gemaakt wordt wanneer je er met je vinger op klikt. De rotate zorgt er voor dat het element kantelt en de scale zorgt voor een kleine opbouw voor een sprong die word uitgevoerd met een translateY.

## 8. Touchend. Blob:
```
a:nth-of-type(7) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.blob {
  animation-name: blob;
  animation-duration: .5s;
  animation-iteration-count: 1;
  background-color: rgb(209, 146, 222) !important;
}

@keyframes blob {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  10% {
    transform: scale(1.4, 0.9) translateY(0);
  }
  30% {
    transform: scale(1.6, 1) translateY(.2rem);
  }
  60% {
    transform: scale(.8, 1.2) translateY(-1rem);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```

De animatie begint pas wanneer de gebruikt het element los laat met een touch device. Het effect wat ik probeer te creeren is een soort kattapult blob effect waardoor er een bolletje weg sprint wanneer je los laat. Dit doe ik door te spelen met de scale van het element en de Y as. 

## 9. Touchmove. Shake:
```
a:nth-of-type(8) {
  position: relative;
  background: var(--highlight-secondary);
  color: var(--secondary);
  border-color: var(--secondary);
}

.shake {
  animation-name: shake;
  animation-duration: .8s;
  animation-iteration-count: 1;
  background-color: rgb(225, 208, 52) !important;
  z-index: 100;
}

@keyframes shake {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  30% {
    transform: scale(1.2, 1.2) translateX(10rem) rotate(5deg);
  }
  70% {
    transform: scale(1.2, 1.2) translateX(10rem) rotate(5deg);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```

Wanneer een gebruiker met een touch device over het element veegt verplaatst het element naar rechts en wordt deze groter met een rotatie. Dit heb ik gedaan met de scale en een rotate. Hij verplaatst doormiddel van de translateX.

## 10. Copy. Happy:
```
.copy-input {
  position: relative;
  color: var(--highlight-secondary);
}

.happy {
  animation-name: happy;
  animation-duration: .3s;
  animation-iteration-count: 1;
  background-color: #b5eac7 !important;
}

@keyframes happy {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  30% {
    transform: scale(1.1, 1.1) rotate(5deg);
  }
  70% {
    transform: scale(.9, .9) rotate(-5deg);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```

Ik vind deze heel leuk. JavaScript kan zien wanneer er een element gekopieerd wordt. Hier heb ik een animatie met CSS aan vast geplakt. Ik heb een "blije" animatie geprobeerd te maken die tevoorschijn komt wanneer je de tekst uit het input veld kopieerd. Dit heb ik gedaan doormiddel van een rotate en een scale.