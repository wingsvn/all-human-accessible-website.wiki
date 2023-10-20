Hi, hier vindt je de analysefase van het development lifecycle.


# sprint review 

Ik heb als allereerst met de OBA groep terug gekeken op de sprint review van de vorige sprint. We hebben de gekregen feedback van de opdrachtgever nog een keer kort besproken en geanalyseerd.
We gaan verder met de oorspronkelijke userstory en nemen onze feedback hierin mee. Verder werken we als team aan een gezamenlijke vormgeving, zodat onze individuele pagina's op elkaar aansluiten.

# accessibility tests
Ik heb een aantal toegankelijkheidstesten uitgevoerd op de OBA website van de vorige sprint. 

## kleur & contrast test
Met behulp van de color contrast analyzer heb ik mijn website gecontroleerd op visuele toegankelijkheid via de checklist van het A11Y PROJECT over kleur contrast. Dit is gebaseerd op de richtlijnen van het WCAG. Zij gaan uit van 3 niveaus voor toegankelijkheid:

A: essentieel

AA: ideal support (minimum)

AAA: specialized support

Hieronder mijn resultaten uit de test:

<img width="650" alt="OBA desktop version" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/11e0a2b9-8bfc-4ba3-897f-16a6215e53ec">

***

**check the contrast for all normal-sized text**
> Level AA compliance requires a contrast ratio of 4.5:1
> Level AAA compliance requires a contrast ratio of 7:1

* De grijze tekst in de navigatiebar en de witte achtergrond - 5:1.
  * Dit is voldoende voor minimum AA niveau, maar niet voldoende voor AAA niveau.
* De zwarte tekst op de main pagina - 17.3:1
  * Dit is voldoende voor zowel minimum AA niveau als voor AAA niveau.
* De grijze tekst op de main pagina - 4.1:1
  * Dit is voor zowel voor minimum AA niveau als voor AAA niveau onvoldoende.
* De rode tekst op de main pagina - 3.3:1
  * Dit is voor zowel voor minimum AA niveau als voor AAA niveau onvoldoende.
* De rode buttons met zwarte tekst - 4:1
  * Dit is voor zowel voor minimum AA niveau als voor AAA niveau onvoldoende.
* de zwarte button met witte tekst - 21:1
  * Het hoogst haalbare contrast en dus voldoende voor AA en AAA niveau.

<img width="172" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/fe258184-8d31-4471-9461-13ea20b1bda8">
<img width="175" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/b274cc6f-15e7-41b5-88fb-afbd7103a550">
<img width="167" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/0844d166-31e0-46cb-aec5-53754f59cf5e">
<img width="168" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/806bc03b-6871-42dd-ad8c-bbe287848ca4">
<img width="170" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/ad249b3a-ff77-42f9-b553-b9a051a0f7ac">
<img width="170" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/5fd8df1a-6724-4ce4-a9e2-52314e38a6e7">

**check the contrast for all large-sized text**
> Level AA compliance requires a contrast ratio of 3:1
> Level AAA compliance requires a contrast ratio of 4.5:1

* Zwarte tekst (h1) op main pagina - 17.3:1
  * Dit is voldoende contrast voor zowel AA als AAA niveau.
* Rode OBA logo - 3.3:1
  * Dit is voldoende voor AA niveau, maar niet voldoende voor AAA niveau.

**check the contrast for all icons**
> Level AA compliance requires a contrast ratio of 3:1.

* De rode buttons met de main achtergond - 3.3:1
  * Deze voldoen aan het minimale contrast voor zowel AA als AAA niveau.
* De zwarte buttons met de main achtergrond - 17.3:1
  * Dit voldoet aan AA en AAA niveau.
* account button - <3:1
  * Deze voldoet niet aan het minimale contrast voor AA en AAA niveau.

<img width="170" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/8904d8a7-1569-44d0-93ec-eb09bfe5826e">

**Check the contrast of border for input elements (text inpunt, radio buttons, checkboxes, etc)**
> Level AA compliance requires a contrast ratio of 3:1

* dark mode switch - 1.4:1
  * Dit is onvoldoende contrast voor zowel AA als AAA niveau.
* toggle en de nav-bar achtergrond - 1.2:1
  * Dit is onvoldoende contrast voor zowel AA als AAA niveau.
* zoek input en nav-bar achtergrond - 1.1:1
  * Dit is onvoldoende contrast voor zowel AA als AAA niveau.

<img width="171" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/bd57fb74-ad23-4358-94dd-82d747ed8a95">
<img width="170" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/9259f272-9973-4651-803d-ce7b7078b3e3">
<img width="172" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/72554285-a71e-4c30-a7f9-0792df2c3f13">

**Check text that overlaps images or video**
> Is text still legible?

* niet van toepassing

**Check custom ::selection colors**
> Is the color contrast you set in your ::selection CSS declaration sufficient? Otherwise someone may not be able read it if they highlight it.

* niet van toepassing


De resultaten van deze toegankelijkheidstesten neem ik samen met de overige feedback mee in het ontwerp- en bouwproces.


## lighthouse audit
Ook heb ik een lighthouse test gerund op mijn OBA website.
Hier uit kwam de score 63.

<img width="454" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/57defd36-c77d-4fdf-821b-81a920e4cbf4">

***

_**names & labels**_

**"buttons do not have an accessible name"**

dit houdt in:
* De button heeft geen naam, iemand die gebruikt maakt van een screenreader, krijgt alleen "button" te horen, maar krijgt geen informatie over waar de button voor dient.

oplossing:
* de button een naam geven of de button verwijderen

<img width="189" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/941a13b6-e06f-470b-a0bf-bc4bcfcd87df">
<img width="245" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/781bee48-2a0b-494f-ab73-7bc607f3dec8">

**"Image elements do not have an [alt] attribute"**

dit houdt in:
* Er staat geen alternatieve beschrijving bij de afbeelding.
* visueel beperkten kunnen niet zien om wat voor een afbeelding het gaat en missen eventueel informatie.

oplossing:
* Een [alt] attribute toevoegen of [alt] leeg laten indien het om een decoratieve element gaat.

_**contrast**_

"background and foreground do not have a sufficient contrast ratio."

dit houdt in:
* Het contrast tussen kleuren op de pagina voldoen niet aan de WCAG richtlijnen.

oplossing:
* met behulp van de color contrast analyzer een beter kleurencontrast tussen elementen uitzoeken.

<img width="118" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/645da7e8-2ded-4d45-b0df-87ac3990e975">

**"List items 'li' are not contained with 'ul', 'ol' or 'menu' parent elements"**

dit houdt in:
* Om voor schermlezer elementen uit een lijst op goede volgorde te volgen, moeten list items ook in de parent elementen staan. Anders weet de screenreader niet om hoeveel items het gaat.

<img width="182" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/5dc0ddc9-ad04-483e-9bd4-27efd92e59e6">


**"Heading elements  are not in a sequentially-descending order"**

dit houdt in:
* heading elementen staan niet op juiste volgorde. h6 staat namelijk na h1.

oplossing:
* h6 veranderen in h2


## handmatige toegankelijkheidstest

### keyboard test

Ik heb de keyboard test gedaan door met de tab toets door de website heen te tabben.

* Hij gaat volgens DOM order.
* De toggle voor het uitklappen van de navigatiebar werkt niet.
* De search bar heeft geen focus ring.
* Interactieve elementen in de navigatiebar hebben een duidelijke focus ring of outline.
* De darkmode switch wordt overgeslagen.
* Interactieve elementen op de hoofdpagina, zoals de verlengen button heeft ook een outline, maar deze is niet heel goed zichtbaar.

<img width="138" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/678eed79-b6d6-4c4e-b55f-ee0bc9e7e125">
<img width="137" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/25140fec-6f83-4631-b4e1-0ce5e246b425">
<img width="114" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/3dc32fdd-f330-4224-b7fb-5d52c2376c39">
<img width="115" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/366d32e1-8b03-42f3-ba97-4fde3af37e65">
<img width="110" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/b231eb03-8e68-477c-854c-8d229a97fcd3">


### screenreader

Dit zijn mijn bevindingen van de screenreader test:

* De website gaat volgens DOM order
* De search bar werkt wanneer de navigatiebar is uitgeklapt, maar wordt overgeslagen wanneer deze is ingeklapt.
* Er wordt aangegeven dat er 8 items zijn in de lijst, maar het zijn er 9.
* Alle interactieve- en non-interactieve elementen hebben een focus ring/outline.
* De account button wordt aangegeven als user.png en ongelabelde afbeelding.
* Buttons worden aangegeven met knop, aangezien er nog geen url bestaat voor de buttons.

### interactive elements test

* De 'verlengen' buttons zijn te onderscheiden met de omringende tekst, ze hebben namelijk een andere styling en springen er uit vanwege de rode kleur.
* Bij het hoveren over de elementen veranderen ze van kleur, misschien niet heel toegankelijk voor iemand met een visuele beperking?


### heading & landmarks test

* De heading hierarchy gaat niet op juiste volgorde.
* Er is een duidelijke lijn tussen de menu bar en de rest van de pagina.










