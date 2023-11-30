Hier beschrijf ik hoe ik mijn CSS heb gestructureerd, met een toelichting over de conventies, custom properties, nesting en BEM benaming. Ook beschrijf ik hoe ik een form heb gemaakt wat ik heb geleerd tijdens deze sprint. 

# Code Conventies
Ik heb voor mezelf 5 conventies uitgekozen waaraan ik mij ga houden tijdens het bouwen van mijn website om mijn code zo overzichtelijk mogelijk te houden. 

1. Indentation
> Gebruik 2 spaces per keer en geen tabs, of een mix van beide. 

✔︎ 
```HTML
 <section>
   <h1>Voorbeeld</h1>
 </section>
```


✗ 
```HTML
 <section>
     <h1>Voorbeeld</h1>
 </section>
```

2. Remove trailing white spaces
> Geen onnodige spaties 

✔︎ 
``` HTML
 <p>Voorbeeld</p> 
```


✗ 
``` HTML
 <p>Voorbeeld </p> 
```


3. Capitalization
> Geen hoofdletters gebruiken

✔︎ 
``` HTML
<section class= "overzicht-cards">
</section>
```

✗
``` HTML
<section class= "Overzicht-Cards">
</section>
```


4. Property Name Stops

✔︎
``` CSS
h1 {
  font-weight: bold;
}
```

✗
``` CSS
h1 {
  font-weight:bold;
}
```

5. HTML Validity
> Gebruik valide HTML. 

✔︎
``` HTML
<section>
<h1>Voorbeeld</h1>
<h2>Voorbeeld</h2>
<p>Dit is een voorbeeld</p>
</section>
```


✗
``` HTML
<section>
<h2>Voorbeeld</h2>
<h1>Voorbeeld</h1>
<p>Dit is een voorbeeld</p>
</section>
```

# Custom Properties

Na de deeltaak 'look-and-feel-custom-properties' te hebben gemaakt, heb ik de custom properties toegepast op mijn website. Ik heb gebruik gemaakt van kleurcodes, font-property en ``@media (prefers-contrast: more)``. 

## 🎨 Kleur
In de ``:root`` gebruik ik de custom properties voor kleurcodes, hiermee kan ik de kleuren (waarden) een naam geven en gebruiken als variabel in mijn CSS bestand. Ik heb ervoor gekozen om de drie meest voorkomende kleuren een naam te geven (primaryColor, secundaryColor & tertiaryColor) en de kleuren die vrijwel altijd hetzelfde blijven de naam van de kleur zelf te geven, zoals zwart en wit. 

``` CSS
:root {
--primaryColor: #46aa64;
--secundaryColor: #0a3250;
--tertiaryColor: #d4e9db;
--grey: #dfe4e5;
--black: #000000
 --white: #ffffff;
}
```

Ook is er in de huisstijl vastgelegd om in verband met toegankelijkheid een media query vast te leggen met `prefers-contrast: more`, zodat er indien nodig een duidelijker contrast ontstaat.

```CSS
@media (prefers-contrast: more) {
  :root {
    --green: #135c29;
  }
}
```

## 🔠 Font

Ik heb ook een font property gebruikt om vrijwel alle properties van de font die vaak voorkomen aan te duiden in 1 line code (shorthand).

 ```CSS
font: normal normal normal 16px/1.5 "AvantGardeGothicMedium";`
```

# Structuur in CSS

## Benaming

In mijn CSS maak ik gebruik van de BEM benaming. Hiermee begin ik met een block, vervolgens met een element. 
Hieronder is een voorbeeldcode hoe ik in mijn huidige project de CSS heb gestructureerd. Hierin staat de styling van de header en het 'logo' van de Buurtcampus/ de Hallen. 

``` CSS
.header {
  min-height: 100vh;
  width: 100%;
  background-image: linear-gradient(rgba(4, 9, 30, 0.7), rgba(4, 9, 30, 0.7)),
    url(assets/amsterdamwest.jpg);
  background-position: center;
  background-size: cover;
  position: relative;
}
```
``` CSS
.header__branding {
  margin: 0.6em;
  font-size: 1.6em;
  font-weight: bold;
}
```

## Nesting
Ik heb ook gebruik gemaakt van CSS Nesting, om mijn css bestand zo overzichtelijk mogelijk te houden en minder te herhalen (DRY ✖︎). Zo hoef ik niet elke keer .text-box te schrijven en alles bij elkaar kan schrijven. 

``` CSS
.text-box & {
  width: 90%;
  color: var(--white);
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;

  & h1 {
    font-size: 50px;
  }

  & p {
    margin: 0.65em 0 2.5em;
    font-size: 14px;
    color: var(--white);
  }
}
```

# Forms
Tijdens de CSS Challenge op 28 november en les van Krijn op 29 november waren we aan de slag gegaan met states en forms. Tijdens de challenge heb ik hiermee geoefend en na de les heb ik geprobeerd dit zelf te maken voor de website om een initiatief aan te melden, want dit vond dit ook een goed moment om ermee te oefenen. Ik heb de form nog geen styling gegeven, maar heb het wel in HTML staan. Ik heb hier ``input type= "text"`` ``"textarea"``, maar ook een ``select`` attribuut voor een dropdown. Ook heb ik er bij alle required bij gezet zodat de gebruiker alle velden moet invullen. 

``` HTML
 <form>
        <h2>Meld je aan</h2>
        <label for="fname">Naam:</label><br />
        <input type="text" required /><br />

        <label for="lname">Wat wil jij aanmelden?</label><br />
        <select name="aanmelden">
          <option value="">Please choose an option</option>
          <option value="evenement">Evenement</option>
          <option value="vrijwilligershulp">Vrijwilligershulp</option>
          <option value="evenement">Dienst</option></select
        ><br />
        <label for="email">Email:</label><br />
        <input type="email" required /><br />

        <label for="message">Praktische informatie over inzending:</label><br />
        <textarea required></textarea><br />

        <input type="submit" />
      </form>
```


