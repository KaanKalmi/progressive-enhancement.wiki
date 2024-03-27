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
### File upload met preview:


## Deze opdracht is done als:
- [ ] Je hebt minstens drie interactie componenten uitgewerkt en gedocumenteerd
- [ ] De breakdownschetsen zijn opgenomen in je wiki
- [ ] Bij elke schets staat een korte uitleg van de code
- [ ] Je werk is te bekijken via GitHub Pages