Mappenstructuur:
- .html -> src/pages hierin horen alle websitepagina's te staan.
- .scss / .css -> css folder voor alle opmaak van de website.
- .js -> Services folder voor alle scripts.
- src/images -> voor alle foto's en PDF's.
- MVC -> Models in de Models folder, Views in de Views folder en Controllers in de Controllers folder.

Frontend:
Gebruik .scss bestanden voor jouw opmaak en importeer deze in de main.scss.

Code conventies:

Frontend:
HTML/SCSS: lowercase - zie [BEM tutorial](https://andrew-barnes.medium.com/bem-and-sass-a-perfect-match-5e48d9bc3894) voor hoe het in elkaar zit.

Javascript: camelCase - ES6 syntax en zie [Javascript guidelines](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript#operators) 

React: PascalCase voor componenten, camelCase voor Javascript/React functies, UPPER_SNAKE_CASE voor globale constanten en kebab-case voor bestands- en folderbenaming. Zie [Rules of React](https://react.dev/reference/rules)

Backend:

C#: camelCase - zie [C# conventies](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

SQL: lowercase - zie [SQL conventies](https://www.sqlstyle.guide/)

Git:
- Maak een branch aan met een voorvoegsel om het doel van de aangemaakte branch te verduidelijken.
- Houd het kort, en maak gebruik van een `-` om woorden op te splitsen voor leesbaarheid.
- Maak zinnige / begrijpbare commits, zodat het meteen overzichtelijk is wat je hebt aangepast aan je code. Gebruik het volgende template voor het schrijven van jouw commits: begin met "voeg toe, pas aan, fix of verwijder" voor wat je hebt gedaan en maak frequente commits als je iets heb gefixt zodat je niet een te grote commit message stuurt.

Voorbeeld: `feature/user-authentication bugfix/fix-login-error hotfix/urgent-patch-crash design/update-navbar refactor/remove-unused-code test/add-unit-tests doc/update-readme`