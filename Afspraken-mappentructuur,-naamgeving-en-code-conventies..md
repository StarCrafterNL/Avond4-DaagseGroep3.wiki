# Projectrichtlijnen

## Mappenstructuur

| Bestandstype | Locatie | Doel |
|---|---|---|
| `.html` | `clientapp/src/pages` | Alle websitepagina's |
| `.scss` / `.css` | `css` | Alle opmaak van de website |
| `.js` | `Services` | Alle scripts |
| Foto's en PDF's | `clientapp/src/images` | Afbeeldingen en documenten |

### MVC

| Onderdeel | Map |
|---|---|
| Models | `Models` |
| Views | `Views` |
| Controllers | `Controllers` |

---

## Frontend

### Opmaak met SCSS

- Gebruik `.scss`-bestanden voor je opmaak, geen losse `.css`-bestanden.
- Importeer elk bestand in `main.scss`. Alleen `main.scss` wordt in de HTML gelinkt.
- Maak per onderdeel of pagina een eigen bestand, zodat teamgenoten niet in dezelfde file werken.
- Begin de bestandsnaam van een partial met een underscore, bijvoorbeeld `_navbar.scss`.

### Opbouw van de `css`-map

```text
css/
├── main.scss <- importeert alle andere bestanden
├── _variables.scss <- kleuren, lettertypen, spacing
├── _base.scss <- reset en standaardstyling (body, h1, a)
├── components/ <- herbruikbare onderdelen
│   ├── _navbar.scss
│   ├── _button.scss
│   └── _card.scss
└── pages/ <- opmaak die bij 1 pagina hoort
    ├── _home.scss
    └── _routes.scss
```

### Naamgeving (BEM)

Gebruik `blok__element--modifier`, allemaal in lowercase.

| Onderdeel | Voorbeeld |
|---|---|
| Blok | `.card` |
| Element | `.card__title` |
| Modifier | `.card--highlighted` |

### Afspraken

- Zet kleuren, lettertypen en afstanden in variabelen (`_variables.scss`), niet los in de code.
- Gebruik geen inline `style="..."` in de HTML.
- Gebruik klassen om te stylen, geen id's.
- Beperk nesting tot maximaal 3 niveaus, anders wordt de CSS moeilijk te lezen.
- Schrijf HTML semantisch (`header`, `nav`, `main`, `section`, `footer`) en geef afbeeldingen een `alt`-tekst.
- Test de pagina op mobiel en desktop.

---

## Code conventies

### Frontend

| Taal | Conventie | Naslag |
|---|---|---|
| HTML / SCSS | `lowercase` | [BEM tutorial](https://andrew-barnes.medium.com/bem-and-sass-a-perfect-match-5e48d9bc3894) |
| JavaScript | `camelCase`, ES6-syntax | [JavaScript guidelines](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript#operators) |

### React

| Wat | Conventie |
|---|---|
| Componenten | `PascalCase` |
| JavaScript- / React-functies | `camelCase` |
| Globale constanten | `UPPER_SNAKE_CASE` |
| Bestands- en foldernamen | `kebab-case` |

Zie [Rules of React](https://react.dev/reference/rules).

### Backend

| Taal | Conventie | Naslag |
|---|---|---|
| C# | `camelCase` | [C# conventies](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) |

### Database

| Taal | Conventie | Naslag |
|---|---|---|
| SQL | `lowercase` | [SQL conventies](https://www.sqlstyle.guide/) |
---

## Git

### Branches

- Werk nooit in de main branch zelf, maak een nieuwe branch aan voor stabiele versies van de main.
- Maak een branch aan met een **voorvoegsel** dat het doel van de branch verduidelijkt.
- Houd de naam kort en splits woorden met een `-` voor leesbaarheid.

| Voorvoegsel | Gebruik | Voorbeeld |
|---|---|---|
| `feature/` | Nieuwe functionaliteit | `feature/user-authentication` |
| `bugfix/` | Een bug oplossen | `bugfix/fix-login-error` |
| `hotfix/` | Dringende reparatie | `hotfix/urgent-patch-crash` |
| `design/` | Aanpassing aan opmaak | `design/update-navbar` |
| `refactor/` | Code opschonen | `refactor/remove-unused-code` |
| `test/` | Tests toevoegen of aanpassen | `test/add-unit-tests` |
| `doc/` | Documentatie | `doc/update-readme` |

### Commits

- Maak zinnige, begrijpelijke commits, zodat meteen duidelijk is wat je hebt aangepast.
- Begin met een van deze werkwoorden: **voeg toe**, **pas aan**, **fix** of **verwijder**.
- Maak **frequente, kleine commits** (bijvoorbeeld direct na een fix), zodat een commit niet te groot wordt.

**Voorbeelden**

```text
voeg toe: bevestigingsvenster bij het verwijderen van een taak
fix: deadline bleef leeg bij maanden met één cijfer
pas aan: kleur van de navigatiebalk
verwijder: ongebruikte functie getOldTasks
```

### Pull requests

- Voordat een pull request wordt aangemaakt, wordt er eerst van de `main` branch gepulld naar de branch waaruit de pull request wordt aangemaakt.
- Een pull request wordt aangemaakt als een user story voldoet aan de DoR en DoD.
- Een pull request mag pas gemerged worden als minimaal 2 personen hiernaar hebben gekeken.
- Wanneer er aanpassingen nodig zijn, dan wordt dit als commentaar toegevoegd in de pull request. Zo niet, dan iets als `LGTM` of een `👍` is zodoende, zolang het duidelijk is dat diegene het goed vindt.