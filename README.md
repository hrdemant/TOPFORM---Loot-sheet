# WoW Forever Loot-tracker

Et lille værktøj til loot masters i WoW Forever. Det kører helt i browseren, uden server og uden installation.

## Funktioner

- Tilføj raidets spillere med class og spec
- Log hvem der har fået hvilket loot (item, boss/raid, modtager, tidspunkt)
- Se antal items pr. spiller, så loot kan fordeles retfærdigt
- Links til BiS-lister pr. spec på [wowtbc.gg](https://wowtbc.gg/warcraftforever/bis-list/)
- BiS-items direkte i værktøjet (pt. Arms og Fury Warrior, hentet 19. dec 2026 fra wowtbc.gg) med boss og raid pr. item
- Når du skriver et item i loot-loggen, ser du hvilke spillere der har det på deres BiS-liste, og boss/raid udfyldes automatisk
- Kopiér loggen som tekst, fx til Discord
- **Delingslink:** Loot masteren trykker "Lav delingslink" og sender linket til resten af raidet. Alle der åbner linket, ser loggen skrivebeskyttet. Linket indeholder selve dataene, så der skal ingen server til.

## Sådan bruges det i en raid

1. Loot masteren åbner siden, tilføjer spillere og logger loot undervejs.
2. Efter hver boss (eller efter raidet) trykker loot masteren på "Lav delingslink" og deler linket i Discord.
3. Andre kan åbne linket og se, hvem der har fået hvad. Knappen "Gem som min egen log" lader en anden officer overtage loggen og redigere videre.

Et delingslink er et øjebliksbillede. Når loggen ændres, skal der laves et nyt link.

Data gemmes i browserens localStorage. Det betyder, at den redigerbare log kun findes i den browser og på den enhed, du bruger.

## Udgiv med GitHub Pages

1. Gå til repoets **Settings** og derefter **Pages**.
2. Under **Build and deployment** vælges **Deploy from a branch**.
3. Vælg branch `main` og mappen `/ (root)`, og tryk **Save**.
4. Efter et par minutter ligger siden på `https://<dit-brugernavn>.github.io/<repo-navn>/`.

## Kilder

BiS-listerne ejes af wowtbc.gg. Dette projekt er ikke tilknyttet wowtbc.gg eller Blizzard.

## Tilføj flere specs

BiS-data ligger i `D` i `index.html`, én række pr. slot: `slot|item|boss|raid`. Brug samme nøgle som i spec-listen `S`, fx `"affliction-warlock"`.
