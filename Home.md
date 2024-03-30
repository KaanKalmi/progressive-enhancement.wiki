# Schetsen:
### FAQ pagina:

***
### Switch Control:
<img src="https://github.com/KaanKalmi/progressive-enhancement/assets/144000125/33ebb2b8-b8d1-49b6-b46c-3aa8c324e8a8" height=650px>

***
### File upload met preview:

***
# Code Uitleg:
### FAQ pagina:

```html
<details>
	<summary>Wat is frontend development?</summary>
	Een frontend developer ...
</details>
<details>
	<summary>Moet ik al kunnen coderen?</summary>
	Nee, je hebt ...
</details>
<details>
	<summary>Wat is een Associate Degree?</summary>
	Een Associate degree-opleiding ...
</details>
```
> `<details>`: Dit is het HTML-element dat een openbaarmakingswidget creëert waarin informatie alleen zichtbaar is wanneer de widget in een "open" staat wordt gezet. Met het element `<summary>` kan een samenvatting of label worden opgegeven.

> `<summary>`: Dit is een onderliggend element van `<details>`. Het vertegenwoordigt een samenvatting, bijschrift of legenda voor de rest van de inhoud van het `<details>`-element. Wanneer een `<details>`-element direct wordt gevolgd door een `<summary>`, vertegenwoordigt de inhoud van de `<summary>` het label voor de openbaarmakingswidget.

> De tekst in de `<summary>` tag ("Wat is frontend development?") is de vraag of titel die altijd zichtbaar zal zijn. Wanneer u op deze tekst klikt, wordt de rest van de inhoud binnen de `<details>`-tag maar buiten de `<summary>`-tag weergegeven of verborgen.

> De tekst binnen de `<details>` maar buiten de `<summary>` ("Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.") is de verborgen inhoud die wordt weergegeven wanneer op de samenvatting wordt geklikt.

```css
details{
	margin: 1rem;
	padding: 1rem;
	background-color: var(--blue);
	border: 1px solid var(--purple);
	border-radius: 5px;
	width: 450px;
}
summary{
	font-size: 1.2rem;
	font-weight: bold;
	color: var(--purple);
	padding: 0.5rem;
	border-radius: 5px;
	cursor: pointer;
}
```
> Er is niks gedaan naast styling met de css voor de FAQ pagina, want je kan het gewoon maken met semantiek html!
***

### Switch Control:
```html
<label class="switch">
	<input type="checkbox">
	<span class="slider round"></span>
</label>
```
> `<label class="switch">`: Dit is een labelelement met de klassenaam "switch". Het labelelement wordt gebruikt om een tekstbeschrijving te geven voor een formulierbesturingselement zoals invoer, en het verbetert de toegankelijkheid. In dit geval wordt het gebruikt als container voor de aangepaste schakelaarbediening.

> `<input type="checkbox">`: Dit is een invoerelement van het type checkbox. Het is het eigenlijke formulierbesturingselement dat de status (aangevinkt of niet-aangevinkt) van de schakelaar vasthoudt. Het is verborgen met behulp van CSS in de originele code die u heeft opgegeven, en in plaats daarvan wordt een aangepaste gebruikersinterface weergegeven.

> `<span class="slider round"></span>`: Dit is een span-element met de klassennamen "slider" en "round". Het wordt gebruikt om het schuifgedeelte van de aangepaste schakelaarbediening te maken. De klasse "slider" wordt gebruikt om het element op te maken als een schakelaarbediening, en de klasse "round" wordt gebruikt om het rond te maken. De stand van de schakelaar (aan of uit) wordt weergegeven door dit element met behulp van CSS naar links of rechts te verplaatsen.

```css
.switch {
	position: relative;
	display: inline-block;
	width: 4em;
	height: 2em;
	border: 5px dotted var(--purple);
	border-radius: 1.8em;
}

.switch input {
	opacity: 0;
	width: 0;
	height: 0;
}

.slider {
	position: absolute;
	cursor: grab;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	background-color: var(--green);
	transition: .4s;
}

.slider:before {
	position: absolute;
	content: "";
	height:1.8rem;
	width: 2rem;
	left: .1rem;
	bottom: .1rem;
	background-color: var(--blue);
	transition: .4s;
}

input:checked+.slider {
	background-color: var(--yellow);
}

input:checked+.slider:before {
	transform: translateX(1.75rem);
}

.slider.round {
	border-radius: 1.8em;
}

.slider.round:before {
	border-radius: 50%;
}
```
> `.switch`: Deze klasse wordt gebruikt voor de hoofdschakelaarcontainer. Het is relatief gepositioneerd om absolute positionering van onderliggende elementen mogelijk te maken. Het wordt weergegeven als een inline-blok met een specifieke breedte en hoogte. Het heeft een gestippelde rand met een kleur die wordt gedefinieerd door de CSS-variabele `--purple`, en de hoeken zijn afgerond.

> `.switch-invoer`: Dit richt zich op het invoerelement binnen de `.switch-container`. De invoer wordt onzichtbaar gemaakt door de dekking, breedte en hoogte in te stellen op 0. Dit wordt meestal gedaan als u het standaard selectievakje wilt verbergen en een aangepast selectievakje wilt maken.

> `.slider`: Deze klasse wordt gebruikt voor het schuifelement van de schakelaar. Het wordt absoluut in de `.switch-container` geplaatst en bestrijkt het hele oppervlak van de container. Het heeft een achtergrondkleur die wordt gedefinieerd door de `--green` CSS-variabele en een overgangseffect voor vloeiende wijzigingen.

> `.slider:before`: Dit richt zich op het pseudo-element vóór de `.slider`. Het bevindt zich absoluut binnen de `.slider` en heeft een specifieke hoogte, breedte en positie. Het heeft een achtergrondkleur die wordt gedefinieerd door de `--blue` CSS-variabele en een overgangseffect voor vloeiende wijzigingen.

> `input:checked + .slider`: Dit richt zich op de .slider onmiddellijk na een gecontroleerde invoer. Het verandert de achtergrondkleur van de `.slider` naar de kleur die wordt gedefinieerd door de `--yellow` CSS-variabele wanneer de invoer wordt gecontroleerd.

> `input:checked + .slider:before`: Dit richt zich op het pseudo-element vóór de `.slider` onmiddellijk na een gecontroleerde invoer. Het verplaatst het pseudo-element naar rechts wanneer de invoer wordt gecontroleerd.

> `.slider.round`: Dit richt zich op de `.slider` met de klassenronde. Het rondt de hoeken van de `.slider` af.

> `.slider.round:before`: Dit richt zich op het pseudo-element vóór de `.slider` met de klassenronde. Het maakt het pseudo-element cirkelvormig.

***
### File upload met preview:
```html
<form method="post">
	<input type="file" name="filename">
	<button type="submit" class="fdnd-button">Uploaden</button>
</form>
```
> `<form method="post">`: Dit is een formulierelement. Het `method="post"` attribuut specificeert hoe formuliergegevens moeten worden verzonden (de formuliergegevens worden verzonden als HTTP-posttransactie).

> `<input type="file" name="filename">`: Dit is een invoerelement met `type="file"`. Hiermee kan de gebruiker een of meer bestanden uit de apparaatopslag selecteren. Zodra een bestand is geselecteerd, kan het via het indienen van een formulier naar een server worden geüpload. Het kenmerk `name="filename"` wordt gebruikt om te verwijzen naar de invoer in de formuliergegevens die naar de server worden verzonden wanneer het formulier wordt verzonden.

> `<button type="submit" class="fdnd-button">Uploaden</button>`: Dit is een knopelement met `type="submit"`. Wanneer op deze knop wordt geklikt, worden de formuliergegevens naar de server verzonden. Het kenmerk `class="fdnd-button"` wordt gebruikt om specifieke CSS-stijlen op de knop toe te passen. De tekst in het knopelement ("Uploaden") is het label dat op de knop wordt weergegeven.

Er is hier geen CSS gebruikt voor iets behalve de kleuren dus ik include het niet.

***
# Deze opdracht is done als:
- [x] Je hebt minstens drie interactie componenten uitgewerkt en gedocumenteerd
- [ ] De breakdownschetsen zijn opgenomen in je wiki
- [ ] Bij elke schets staat een korte uitleg van de code
- [x] Je werk is te bekijken via GitHub Pages