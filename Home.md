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

# Bouwen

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

<img width="500" alt="Scherm­afbeelding 2023-12-12 om 21 44 44" src="https://github.com/DamianR2004/fix-the-flow-ui-
events/assets/144007686/450b1e58-5708-4162-bcc9-7d792437074a">

[Mouseover Event JS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/script/main.js#L67-L80)

[Mouseover Event CSS](https://github.com/DamianR2004/fix-the-flow-ui-events/blob/7a4082092afc816b7cbef4541260bf770213616a/assets/style/style.css#L209-L215)

### Bronnen

# Integreren



# Testen