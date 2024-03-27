## Schetsen:
### FAQ pagina:

### Switch Control:
<img src="https://github.com/KaanKalmi/progressive-enhancement/assets/144000125/33ebb2b8-b8d1-49b6-b46c-3aa8c324e8a8" height=650px>

### File upload met preview:


## Code Uitleg:
### FAQ pagina:

### Switch Control:
```html
<label class="switch">
	<input type="checkbox">
	<span class="slider round"></span>
</label>
```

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
`.switch`: Deze klasse wordt gebruikt voor de hoofdschakelaarcontainer. Het is relatief gepositioneerd om absolute positionering van onderliggende elementen mogelijk te maken. Het wordt weergegeven als een inline-blok met een specifieke breedte en hoogte. Het heeft een gestippelde rand met een kleur die wordt gedefinieerd door de CSS-variabele `--purple`, en de hoeken zijn afgerond.

`.switch-invoer`: Dit richt zich op het invoerelement binnen de `.switch-container`. De invoer wordt onzichtbaar gemaakt door de dekking, breedte en hoogte in te stellen op 0. Dit wordt meestal gedaan als u het standaard selectievakje wilt verbergen en een aangepast selectievakje wilt maken.

`.slider`: Deze klasse wordt gebruikt voor het schuifelement van de schakelaar. Het wordt absoluut in de `.switch-container` geplaatst en bestrijkt het hele oppervlak van de container. Het heeft een achtergrondkleur die wordt gedefinieerd door de `--green` CSS-variabele en een overgangseffect voor vloeiende wijzigingen.

`.slider:before`: Dit richt zich op het pseudo-element vóór de `.slider`. Het bevindt zich absoluut binnen de `.slider` en heeft een specifieke hoogte, breedte en positie. Het heeft een achtergrondkleur die wordt gedefinieerd door de `--blue` CSS-variabele en een overgangseffect voor vloeiende wijzigingen.

`input:checked + .slider`: Dit richt zich op de .slider onmiddellijk na een gecontroleerde invoer. Het verandert de achtergrondkleur van de `.slider` naar de kleur die wordt gedefinieerd door de `--yellow` CSS-variabele wanneer de invoer wordt gecontroleerd.

`input:checked + .slider:before`: Dit richt zich op het pseudo-element vóór de `.slider` onmiddellijk na een gecontroleerde invoer. Het verplaatst het pseudo-element naar rechts wanneer de invoer wordt gecontroleerd.

`.slider.round`: Dit richt zich op de `.slider` met de klassenronde. Het rondt de hoeken van de `.slider` af.

`.slider.round:before`: Dit richt zich op het pseudo-element vóór de `.slider` met de klassenronde. Het maakt het pseudo-element cirkelvormig.

### File upload met preview:


## Deze opdracht is done als:
- [ ] Je hebt minstens drie interactie componenten uitgewerkt en gedocumenteerd
- [ ] De breakdownschetsen zijn opgenomen in je wiki
- [ ] Bij elke schets staat een korte uitleg van de code
- [ ] Je werk is te bekijken via GitHub Pages