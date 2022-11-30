# Look and Feel (Sprint 4)

_Voor deze leertaak gelden de gedragscriteria voor sprint 4:_

_Communiceren: Luistert naar wat een ander zegt en neemt dit serieus_<br>
_Probleemoplossend vermogen: Analyseert een vraag en volgt de aangeboden oplossingsrichting_<br>
_Probleemoplossend vermogen: Gebruikt aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren_<br>

_Deze opdracht is done als:_

 _...de door jou gemaakte onderdelen onderbouwd en aantoonbaar voldoen aan de huisstijl van de opdrachtgever_<br>
 _...je hebt gewerkt volgens de verschillende fases van de development-lifecycle_<br>
 _...je hebt je werk gedocumenteerd in de Readme en Wiki (user story, ontwerpbeslissingen, schetsen en code voorbeelden)_<br>
 _...de website op Github staat en een live url heeft_

## Analyseren 🔍

- living style guide opdracht (geen huisstijl meegekregen vanuit opdrachtgever dus in overleg met groepje/opdrachtgever keuzes gemaakt)
- besloten opnieuw te beginnen met dezelfde user story maar nu de huisstijl te implementeren
- in nieuwe versie ook custom properties gebruiken (deeltaak)
- feedback klasgenoten: groene achtergrond uit vorige versie niet nice: wellicht witte achtergrond?

- geprobeerd mn eigen ontwerp aan te passen obv nieuwe huisstijl. Erg lelijk, zie voorbeeld:
<img width="300" alt="25-11-22-PlantSwap-poging-huisstijl(iPhone SE)" src="https://user-images.githubusercontent.com/112861180/204537279-e1255def-8ae8-4738-9ac2-f18023504d2d.png">


## Ontwerpen ✏️

plan van aanpak:
- schets gebaseerd op oorspronkelijke idee maar nieuwe schets gemaakt:
<br>
<img width="600" alt="29-11-2022-plantswap-schets-sprint-4" src="https://user-images.githubusercontent.com/112861180/204537939-e342d925-313c-4569-ad1f-f1e9309ded95.jpeg">
<br>
- atomic design: losse atom->molecule->organisms->templates->pages (en dan aparte molecules voor responsive) 
- custom properties in css implementeren (deeltaak) -> bijv voor kleurthema op pagina (DRY!)
- wireframe maken
- nieuwe kleur groen van opdrachtgever 4E7141 (deze als custom property?)
- feedback van klasgenoten verwerkt (het grote groene vlak verwijderd en wit gebruikt als achtergrond)





## Bouwen 🛠

- mbv VSC mijn code van sprint 3 gestript en deels herschreven, de layout voor een groot deel behouden. 
- footer toegevoegd met form voor nieuwsbrief (werkt nog niet)
- extra buttons (of links die eruit zien als button) toegevoegd voor aanmelden workshop
- navigatie menu toegevoegd in header (voor mobiel nog niet gelukt om hamburger menu te maken)
- focus op mobile first bouwen en vanaf daar naar groter scherm

## Integreren ⚙

- mbv github desktop commits gedaan
- live link gemaakt op pages (nog wel updaten aan het eind van deze sprint zodat de nieuwste versie online staat)

## Testen 🩺

- responsive testen
- accessibility testen (evt sprint 3 checkpoint doen als ik hieraan toe kom)
- nog doen: vragen aan klasgenoten of ze mijn site willen checken in hun browser/device (en issues inschieten)

## Custom Properties🪄(deeltaak)

- extra uitleg gevraagd op gekkedingennamaakdinsdag
- de theorie snap ik, toepassen zelf is nog niet gelukt, work in progress maar hoop dat ik het af krijg voor vrijdag (nu woensdagochtend)

_Deze deeltaak hoort bij het gedragscriterium:_
<br>
<br>
_Probleemoplossend vermogen: Je gebruikt aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren_

_Deze opdracht is done als je:_

 _...custom properties gebruikt_<br>
 _...een betere structuur hebt toegepast in jouw CSS bestand(en) en dit hebt gedocumenteerd in de wiki van de leertaak_<br>
 _...container queries of media queries op basis van styles hebt gebruikt_

Analyseren: 
<br>
-> wat zijn custom properties? proberen te begrijpen wat het is en hoe ik het kan gebruiken.
-> custom properties kun je gebruiken om terugkomende css variabelen te bundelen zodat je niet alles een voor een hoeft aan te passen. Zorgt voor nettere/beknoptere code, je herhaalt jezelf niet (DRY!) en je kunt bijv een kleur thema in een keer aanpassen = minder fout gevoelig. Dit doe je zo: 
<br>
:root {
  --main-bg-color: brown;
}
<br>
- bron: workshop Cyd
- bron: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
<br>
Ontwerpen:<br>
- nieuwe kleur groen van opdrachtgever 4E7141 -> rgb(78, 113, 65) (deze als custom property?)

Bouwen:<br>
Integreren:<br>
Testen:


## Living Styleguide 🗺 (deeltaak) 

_Deze deeltaak hoort bij het gedragscriterium:_
<br>
<br>
_Samenwerken: Draagt verantwoording voor eigen resultaten en verwerkt ontvangen feedback._

_Deze opdracht is done als:_

 _...een Interface Inventory is opgenomen in de wiki_<br>
 _...een living styleguide is gemaakt met HTML en CSS_<br>
 _...de living styleguide te bekijken is via Github pages_

<br>
- living style guide opdracht (geen huisstijl meegekregen vanuit opdrachtgever dus in overleg met groepje/opdrachtgever keuzes gemaakt)




------------------ notes random:
pseudo-classes NAA

a:link — when the user has not visited, hovered, or clicked on a link
a:visited — after the user has visited the link
a:hover — when the user hovers their mouse over the link
a:active — as the user is clicking on the link



