# Dear Eline – oppsett (ca. 10 minutter, gratis)

Appen ligger gratis på GitHub Pages. Sangene lagres i samme sted, så PC-en trenger ikke stå på.

1. Lag en gratis konto på https://github.com (hvis du ikke har en).
2. Trykk **+** øverst til høyre → **New repository**. Navn: `dear-eline`. Velg **Public**. Trykk **Create repository**.
3. På siden som kommer: trykk **uploading an existing file**. Dra inn ALLE filene fra zip-en (index.html, upload.html, songs.json, manifest.webmanifest, icon.svg, icon-180.png, icon-192.png, icon-512.png). Trykk **Commit changes**.
4. Gå til **Settings → Pages**. Under "Branch" velg `main` og `/ (root)`, trykk **Save**. Etter 1–2 minutter er appen ute på:
   `https://BRUKERNAVN.github.io/dear-eline/`  ← lenken til Eline
   `https://BRUKERNAVN.github.io/dear-eline/upload.html`  ← din opplastingsside
5. Lag nøkkelen (passordet) til opplastingssiden:
   https://github.com/settings/personal-access-tokens/new
   - Navn: `dear-eline`, Expiration: velg lengst mulig (eller "No expiration")
   - Repository access: **Only select repositories** → `dear-eline`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Trykk **Generate token** og kopier den (starter med `github_pat_`).
6. Åpne opplastingssiden på PC-en, lim inn nøkkelen og trykk **Logg inn**. Den huskes i den nettleseren.

**Eline på telefonen:** åpne lenken i Safari (iPhone) → Del → **Legg til på Hjem-skjerm**. På Android: Chrome → ⋮ → **Legg til på startskjerm**. Da får hun et eget ikon og appen åpnes i fullskjerm med hjertet.

Merk: Repoet er offentlig (gratis-versjonen av GitHub Pages krever det). Ingen finner det uten lenken, men den som har lenken kan høre sangene.
