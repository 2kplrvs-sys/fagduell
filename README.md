# Fagduell – Vg2 kjemiprosess- og laboratoriefag

En duell for to spillere eller to lag på samme skjerm. Begge får det samme flervalgsspørsmålet, og den som svarer riktig først får poenget.

## Innhold
- `index.html` – hele spillet i én fil (HTML, CSS og JavaScript). Ingen installasjon eller server trengs.

## Publisere med GitHub Pages
1. Lag et nytt repository på GitHub, for eksempel `fagduell`.
2. Last opp `index.html` og `README.md` (Add file → Upload files → Commit).
3. Gå til **Settings → Pages**.
4. Under *Build and deployment* velger du **Deploy from a branch**, branch `main` og mappe `/ (root)`, og trykker **Save**.
5. Etter et par minutter ligger spillet på `https://<brukernavn>.github.io/fagduell/`.

Du kan også åpne `index.html` direkte i nettleseren uten GitHub.

## Bruk
- **Skjerm:** nettbrett (ansikt til ansikt) eller tavle/PC (side om side).
- **Tastatur (side om side):** blå bruker A S D F, oransje bruker H J K L. Esc avslutter.
- **Format:** 1 mot 1 eller 2 mot 2.
- **Nivå:** lett, middels, vanskelig eller blandet.
- **Innstillinger:** først til 5/7/10/15 poeng, tidsgrense, minuspoeng for feil svar, lyd.
- **Egne spørsmål:** ett per linje i feltet nederst:
  `Spørsmål ; Riktig svar ; Feil 1 ; Feil 2 ; Feil 3`
  Egne spørsmål og innstillinger lagres i nettleseren (localStorage), ikke i repositoryet.

## Legge til faste spørsmål i koden
Søk etter `const B=[` i `index.html`. Hvert spørsmål er en linje:

```js
['tema',nivå,'Spørsmål','Riktig svar','Feil 1','Feil 2','Feil 3','Valgfri forklaring'],
```

Nivå er `1` (lett), `2` (middels) eller `3` (vanskelig). Eksempel:

```js
['hms',2,'Hva står SJA for?','Sikker jobbanalyse','Sikkerhet og jobbansvar','System for jobbavvik','Sikkerhetsjournal for arbeid'],
```

Gyldige tema: `beregning`, `ph`, `enheter`, `balanse`, `pid`, `hms`, `lab`, `prosess`, `industri`.

Regneoppgavene som lages på nytt hver gang, ligger i `const G={`. Hver av dem har `l:[…]`, som sier hvilke nivåer den dekker.

## Merk
Skrifttypene (Barlow) hentes fra Google Fonts. Uten internett brukes systemets standardskrift, og spillet virker som før.
