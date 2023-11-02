# issues aanmaken

Allereerst heb ik issues aangemaakt op mijn repository vanuit de feedback van de opdrachtgever en vanuit de resultaten die uit de toegankelijkheid test kwamen.

# bouwen

Ik heb een poging gedaan om nieuwe HTML en CSS code te schrijven voor de mijn OBA platform. Ik ben begonnen met het herschrijven van de format van Amber vanaf een lege html document. Hier zaten namelijk nog veel toegankelijkheid problemen in. Dit ging in eerste instantie wel goed, maar ik merkte dat het me veel tijd kostte en ik het op deze manier niet af ga krijgen. Ik heb toen besloten om Amber' code te kopiëren en waar nodig te verbeteren. 
De nav bar had problemen met de toegankelijkheid bij het gebruik van een screenreader. Ik heb in de HTML alle list items in de unordered list geplaatst. De search-box, de uitlog knop en de darmode switch stonden hier eerder namelijk niet in. Verder heb ik niet-semantische elementen weggehaald en dit heb ik ook aangepast in de CSS.

```HTML
<ul class="menu-links">
                    <li class="search-box">
                        <i class='bx bx-search icon'></i>
                        <input type="text" placeholder="Zoek...">
                    </li> ...

                    ...
                    <li class="mode">
                        <div class="sun-moon">
                            <i class='bx bx-moon icon moon'></i>
                            <i class='bx bx-sun icon sun'></i>
                        </div>
                        <span class="mode-text text">Dark mode</span>
    
                        <div class="toggle-switch">
                            <span class="switch"></span>
                        </div>
                    </li>
                </ul>
```

Vervolgens heb ik mijn gedeelte wel helemaal vanaf 0 gecodeerd.
Boeken had ik al staan, DVD's en CD's heb ik toegevoegd. Ik heb deze categorieën allemaal in een aparte div gezet om duidelijk onderscheid te maken. De artikelen per categorie heb ik naast elkaar gezet door middel van CSS flex.
Ik heb dit keer de heading hiërarchie aangehouden en de grootte aangepast via font-size. Ook wilde ik dus een doorklik systeem hebben voor het volgende boek of de volgende CD/DVD in de rij die niet gelijk zichtbaar zijn. Dit is niet helemaal gelukt, voor nu heb ik alleen nog even een scroll-bar gebouwd via 'overflow: scroll'. Maar dit is niet voor iedereen zo toegankelijk. Boeken die bijna ingeleverd moeten worden krijgen een rode tekst kleur en de rest blijft zwart, om attentie op te wekken. Daarna heb ik nog media query toegepast voor een desktop versie.

```CSS
.boek {
    display: flex;
    overflow: scroll;
```

```CSS
@media screen and (min-width: 50rem) {
    article img {
        width: 14rem;
        height: auto;
    }
}
```

En als laatst heb ik me gericht op de toegankelijkheid in kleur en contrast. De rode tekst en button hadden geen voldoende contrast volgens het WCAG. Ik heb deze een donkerdere tint rood gegeven zodat het contrast wel genoeg is. Dit heb ik bepaald m.b.v de colour contrast analyzer. Hetzelfde geldt voor de darkmode switch.

<img width="225" alt="image" src="https://github.com/wingsvn/all-human-accessible-website/assets/144009709/9b8c410b-bf2e-479e-baeb-180726405b49">



