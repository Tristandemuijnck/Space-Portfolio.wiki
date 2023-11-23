# Bouwen

## Project setup
Ik ben begonnen met het opzetten van het project. Ik maak een project aan met `npm create svelte@latest we-love-web`.
Vervolgens maak ik een aantal folders aan zoals `lib`, `routes`, `static`. In `lib` plaats ik al mijn components voor dit project. `Routes` is voor het maken van nieuwe routes. Dit is ook waar alle pages in staan. `static` wordt gebruikt voor fonts, styles en images.

<img src="https://user-images.githubusercontent.com/43402897/233851729-fab9fc7e-fc5b-4b40-8505-43fc423fb49c.png" height="400">


## Global css
De global css bestaat uit reset classes, font imports en root variables. Deze wordt in de app.html file geimporteerd , zodat de style overal wordt toegepast.  

<img src="https://user-images.githubusercontent.com/43402897/233851684-57604cdc-c4b7-4aff-abf7-dc73988be04b.png" width="500">

## Index
Ik ben begonnen met het maken van de landing page. Hier heb ik gewerkt met een aantal components.  

### Nav
Als eerste heb ik het navigatie component gemaakt. Hier moet een logo en een menu button komen. Vervolgens moeten de linkjes tevoorschijn komen als er op de menu button wordt geklikt. Dit heb ik als volgt gemaakt:

```svelte
<!-- on:click op een button om het menu te openen -->
<button on:click={toggleMenu} class="menu-btn" id="menu-btn">Menu</button>
``` 

Dit is een functie van Svelte en werkt hetzelfde als de eventListener van Javascript. toggleMenu is hier een functie die true of false teruggeeft.

```javascript
let isMenuOpen = false

function toggleMenu() {
    isMenuOpen = !isMenuOpen
}
```

Vervolgens staat er een class:open op de navigatie overlay met linkjes. Dit zorgt ervoor dat de class 'open' alleen wordt toegepast als isMenuOpen true is. Op deze manier kan ik het menu verbergen totdat er op de menu button is geklikt. 

```svelte
<!-- Navigation -->
<div class="nav-overlay" class:open={isMenuOpen} id="nav-overlay">
```

Ten slotte zet ik dezelfde on:click functie op alle linkjes binnen de navigatie. Dit zorgt ervoor dat het menu weer verdwijnt als er op een linkje wordt geklikt en er een andere page wordt geladen.

```svelte
<!-- Nav links -->
<ul>
    <li><a href="/" on:click={toggleMenu}>Home</a></li>
    <li><a href="/projects" on:click={toggleMenu}>Projects</a></li>
    <li><a href="/weloveweb" on:click={toggleMenu}>We<span>🧡</span>Web</a></li>
    <li><a href="/logboek" on:click={toggleMenu}>Logboek</a></li>
</ul>
```

# Rebuild
Ik heb besloten om een nieuwe versie van deze website te maken. Ik probeer met dit ontwerp meer gebruik te maken van typografie en witruimte.

## Setup
Deze versie ga ik maken in de V2 branch, zodat de eerste versie behouden blijft. Ik zorg er tijdens het integreren voor dat de deployment op de V2 branch zit.