# Dear Eline – oppsett (ca. 15 minutter, gratis)

Appen ligger på GitHub Pages (offentlig repo, bare koden). Sangene og tekstene ligger i et **privat** repo.
Eline taster inn en kode én gang, og uten den koden kan ingen høre noe.

## 1. Appen (repoet `Dear-Eline`, som du allerede har laget)
1. Trykk **uploading an existing file** og dra inn: `index.html`, `upload.html`, `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png`. Trykk **Commit changes**.
2. **Settings → Pages** → Branch: `main`, `/ (root)` → **Save**.

## 2. Sang-repoet (privat)
1. **+** → **New repository**. Navn: `Dear-Eline-sanger`. Velg **Private**. Huk av **Add a README file**. Trykk **Create repository**.

## 3. Din nøkkel (passordet til opplastingssiden)
https://github.com/settings/personal-access-tokens/new
- Navn: `dear-eline-magnus`, Expiration: lengst mulig
- Repository access: **Only select repositories** → velg både `Dear-Eline` og `Dear-Eline-sanger`
- Repository permissions → **Contents: Read and write**
- **Generate token**, kopier den.

## 4. Elines nøkkel (bare lesetilgang)
Samme side, lag ett token til:
- Navn: `dear-eline-eline`, Expiration: **No expiration** (ellers slutter appen hennes å virke når den går ut)
- Repository access: **Only select repositories** → bare `Dear-Eline-sanger`
- Repository permissions → **Contents: Read-only**
- **Generate token**, kopier den.

## 5. Koble alt sammen
1. Åpne https://suchern.github.io/Dear-Eline/upload.html
2. Lim inn **din** nøkkel, sjekk at sang-repoet står som `Suchern/Dear-Eline-sanger`, trykk **Logg inn**.
3. Under **Elines kode**: lim inn **Elines** nøkkel og velg koden hun skal taste (minst 8 tegn). Trykk **Lagre koden**.
4. Last opp første sang.

## 6. Eline på telefonen
1. Åpne https://suchern.github.io/Dear-Eline/
2. iPhone: Safari → Del → **Legg til på Hjem-skjerm**. Android: Chrome → ⋮ → **Legg til på startskjerm**.
3. Åpne appen **fra ikonet** og tast koden der. (På iPhone husker ikonet og Safari hver sin ting, så koden må tastes i appen fra ikonet.)

Sanger hun har hørt på blir lagret på telefonen, så de spiller også der dekningen er dårlig.
