# Analyseren

Voor deze opdracht moesten we door middel van verschillende events in Javascript elementen interactiever maken. Uit de 20 soorten die er zijn heb ik voor deze opdracht er 10 gemaakt namelijk:


* click
* dblclick
* keypress
* keyup
* keydown
* mouseover
* mouseleave
* focus
* mousemove
* animationend

Ik vind dit een hele handige opdracht omdat ik nog bijna geen javascript ken/heb gebruikt. Dus dit helpt mij zeker om het beter te leren en te begrijpen. In deze wiki ga ik er wat dieper op in hoe ik dit allemaal heb ontworpen en gebouwd. 


# Ontwerpen

Voordat ik kon beginnen met bouwen heb ik eerst moeten ontwerpen zodat ik een idee had van wat ik moest doen. Door middel van een van de bronnen heb ik de 10 events uitgekozen die ik ook heb gebouwd. Van tevoren wist ik nog niet heel goed hoe de animaties er uit kwamen te zien dus het schetsen was erg lastig en heb veel er later nog bij bedacht. Wel heb ik op mijn schets de events en sommige CSS elementen erbij neergezet. Deze heb ik hieronder ingevoegd: 
![IMG_4291](https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/8d07b444-2234-4ce0-90fe-bcf5ab573d18)

# Bouwen/Integreren

Voor het bouwen in javascript heb ik gebruik gemaakt van de 3 'basis onderdelen' namelijk:

- document.queryselector
- add.Eventlistener
- classList.toggle

Deze werken als volgt:

1. Kan een element uit de html naar javascript 'overbrengen', door dit een naam te geven kan het verder worden bewerkt.
2. Hiermee is het mogelijk om 1 van de 20 events 'op te roepen' 
3. Met deze regel kan je de css laten uitvoeren door de class te linken


Door deze 3 stapsgewijs te gebruiken is het best fijn om dingen in javascript te laten werken, ook is het duidelijk wat ze doen. 


Ook heb ik hieronder nog wat informatie ingevoegd over de events die ik heb gekozen en hoe ze werken.

##  Click

Door op de button of op het element te klikken is het mogelijk om een interactie toe te voegen. Zelf heb ik het gebruikt om een element weg te laten 'vliegen' en om de achtergrond kleur aan te passen. Door toggle te gebruiken is het ook weer mogelijk om deze interactie uit te zetten. Hieronder heb ik nog een snippet van mijn javascript met een screenshot neergezet:

[Click Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L37-L64)

[Click Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L103-L206)

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 20 29 51" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/adec8cfd-02dc-4a7d-a148-f5eced1d59ba">


##  Dblclick

Als er dubbel op een element of button wordt geklikt dan wordt de interactie geactiveerd. In mijn voorbeeld heb ik dit ook toegepast. Want als er dubbel wordt gelikt op mijn eerste a element dan opent er een nieuwe pagina. Dit heb ik gedaan met window.open en de toevoeging van een link. Hier heb ik geen toggle toegevoegd omdat het onnodig was. Hieronder heb ik nog een snippet van mijn JS ingevoegd, dit keer zonder screenshot omdat het niet te laten zien is.

[Dblclick Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L17-L30)




##  Keypress

Wanneer er op een bepaalde toets op het toetsenbord wordt gelikt dan wordt er een bepaalde interactie uitgevoerd. In mijn site heb ik ervoor gezorgd dat er een animatie ontstaat als er op de letter 'o' wordt geklikt. Dit heb ik gedaan door ```if (e.key === 'o')``` te gebruiken. Want als er op de key 'o' is geklikt dan wordt de functie uitgevoerd, ook is dit weer uit te zetten omdat toggle er in is gezet. Hieronder heb ik een screenshot van de animatie met de snippets van JS en CSS ingevoegd:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 20 53 17" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/1dfe873f-f9c8-4a19-bf50-9ec7bda60cdd">


[Keypress Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L102-L112)

[Keypress Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L226-L232)


## Keyup

Dit lijk heel erg op het event hiervoor want als er op een hoofdletter op het toetsenbord wordt geklik dan wordt er een interactie uitgevoerd.  In mijn site heb ik dit ook weer toegevoegd en is de interactie alleen te zien als er op de hoofdletter  'M' wordt geklikt. Dit heb ik gedaan door ```if (e.key === 'M')``` te gebruiken. Als er op een andere toets wordt geklikt dan werkt het niet. Hieronder heb ik wederom een screenshot van de animatie met de snippets van JS en CSS ingevoegd:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 20 42 45" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/8f2d2cbd-892b-4966-bae7-b04d981a4f96">


[Keyup Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L120-L130)

[Keyup Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L234-L240)

## Keydown 

Net als de andere 2 lijken ze weer erg op elkaar. Hier is het zo als er specifiek op een kleine letter wordt geklikt dat er een interactie wordt uitgevoerd. In mijn site heb ik dit toegepast door ```if (e.key === 's')``` te gebruiken. En ook is het weer als er op de grote letter S wordt geklikt dan gaat de interactie niet door. Hieronder staat weer de snippets van JS en CSS en een screenshot van de animatie:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 20 59 23" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/c042b8c0-8a06-48b6-b369-d94336ed3633">



[Keydown Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L83-L95)

[Keydown Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L218-L224)


## Mouseover 

Ook heb ik nog het mouseover event ingevoegd. Deze functie lijkt heel erg op 'hover' binnen CSS want als er met de cursor over het element gaat dan wordt de functie uitgevoerd. In mijn voorbeeld draait het element als de muis er overheen gaat. Ook heb ik weer gebruik gemaakt van toggle, dus als de muis er niet meer opzit dan stopt de interactie. Hieronder heb ik weer een screenshot van de animatie met de 2 snippets neergezet:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 21 44 44" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/fac2797c-e997-47d7-a5dd-fb96636fb730">


[Mouseover Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L67-L80)

[Mouseover Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L209-L215)

## Mouseleave

Daarnaast heb ik ook nog een mouseleave ingevoegd. Dit is bijna het tegenovergestelde van de mouseover. Hier gaat de interactie pas werken als de cursor stopt met het aanraken van een button of ander element. Dit heb ik in mijn website gebruikt want als de muis stopt met het aanraken van het a element wordt het groter door middel van ```scale```, en ook hier heb ik weer toggle gebruikt. Hieronder heb ik weer een screenshot en beide snippets ingevoegd:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 21 53 15" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/69414216-77ab-41bd-bafb-64a93942bfc1">

[Mouseleave Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L132-L145)

[Mouseleave Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L244-L248)

## Focus

Wat ook nog een leuk event is is het gebruik van focus. Hiermee activeert de interactie pas als je door de website heen tabbed en het 'uitgekozen' element raakt. Ik heb geen idee of dit heel erg handig is om te gebruiken als er een screenreader wordt gebruikt aangezien er allemaal animaties kunnen komen, dan is het nog de vraag of er een alt of title wordt voorgelezen. Dit heb ik in mijn site gebruikt door het element van kleur te veranderen en een rotate toe te voegen. Hieronder heb ik weer een screenshot uit mijn eigen site ingevoegd en de 2 snippets:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 22 04 31" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/cf31a72b-d0fa-49a5-82c0-4e8ec51a4fab">

[Focus Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L148-L157)

[Focus Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L250-L258)


## Mousemove

Voor het gebruik van dit event had ik wat hulp nodig aangezien ik dit erg lastig vond, de bedoeling is dat de muis de coordinaten registreert als de gebruiker ergens anders op de pagina aan het scrollen is. Zelf heb ik dit event gebruikt in combinatie met een 'click' event. Hierdoor blijft het element die aangewezen is de hele tijd de cursor volgen. Hieronder heb ik weer een de 2 snippets en een screenshot ingevoegd:

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 23 11 31" src="https://github.com/DamianR2004/fix-the-flow-ui-events/assets/144007686/0684c0ba-7536-4f4b-a07a-b26f2dc4fcf2">

[MouseMove Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L163-L185)

[MouseMove Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L307-L309)

## Animationend

Dit zorgt ervoor dat een animatie ook stopt als hij afgelopen is. Ik heb dit wel in mijn site zitten maar ik kan niet zien wat het daadwerkelijk doet. Ik moet hier nog even speciaal voor gaan kijken ov het überhaupt werkt en op welke manier. Ik heb hier alsnog 1 code snippet ingevoegd:

[Animationend Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L45)

## Reflectie

Over het algemeen vond ik dit een leuke opdracht om te doen, zoals ik al eerder had gezegd had ik nog nooit Javascript gebruikt dus kon dit best nog wel een uitdaging zijn. Maar toen ik het doorhad was het best goed te doen. Soms was het nog even lastig om verschillende events te vinden en wat ze precies doen maar dit kwam ook helemaal goed. 

Ik vond het nog wel erg lastig om animaties te bedenken bij de elementen. Dus heb ik gebruik gemaakt van de laatst aangeleerde stof die ik van Sanne heb gekregen tijdens de CSS challenges. Hiermee heb ik veel van deze animaties zoals transform, translate, rotate en keyframe weten te gebruiken.


### Bronnen

- https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/
- https://www.kirupa.com/html5/mouse_events_in_javascript.htm
- https://www.kirupa.com/html5/keyboard_events_in_javascript.htm
- https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector
- https://developer.mozilla.org/en-US/docs/Web/API/Element/classList
- https://developer.mozilla.org/en-US/docs/Web/API/UI_Events
- https://developer.mozilla.org/en-US/docs/Web/API/Element/click_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/dblclick_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/keypress_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/keyup_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseover_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseleave_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/focus_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/mousemove_event
- https://developer.mozilla.org/en-US/docs/Web/API/Element/animationend_event





# Testen


Na het live zetten van mijn website kwam ik erachter dat de key down/up/press niet werkt binnen Safari. Ik heb binnen VSCode de liveserver ingesteld op Chrome. In deze browser werken deze events wel zonder problemen, wanneer ik in de console in de inspector kijk worden er geen errors gegeven. Ik heb op internet nog een rondgezocht waar dit aan kon liggen en zag dat meer mensen dit probleem hebben. Ik kon er echter nog niet achterkomen hoe dit op te lossen is, dus gebruik ik het nu in google chrome.

* 