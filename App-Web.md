# App Web

Branche : [`web-converter`](https://github.com/TheDEMON78/Anyform/tree/web-converter)
Code : dossier `public/`
En ligne : **[thedemon78.github.io/Anyform](https://thedemon78.github.io/Anyform/)**

## Fonctionnement

App statique 100% client-side : aucun serveur, aucun backend, aucune build step. Toutes
les librairies tierces (ImageTracer.js, SheetJS, heic2any, UTIF.js, ffmpeg.wasm) sont
vendorisées localement dans `public/vendor/` — aucun appel réseau externe, même pour la
vidéo/l'audio ou le décodage HEIC.

### Interface

1. Choisir le type de fichier via les onglets (Image / Données / Audio / Vidéo)
2. Choisir le format d'entrée et de sortie
3. Déposer un fichier (glisser-déposer ou clic)
4. Cliquer sur "Convertir"

Pendant la conversion : le bouton affiche un spinner, une barre de progression suit
l'avancement réel pour l'audio/vidéo (événement `progress` de ffmpeg.wasm). Le résultat
s'affiche dans une carte dédiée (nom, taille, bouton télécharger, bouton nouveau fichier),
en plus du téléchargement automatique.

### Formats

- **Images** : SVG, PNG, JPG, WebP, GIF, BMP, HEIC en entrée ⇄ PNG/JPG/WebP/AVIF/ICO/TIFF/SVG
  en sortie. Vectorisation raster → SVG via ImageTracer.js. Décodage HEIC via
  `heic2any`/libheif WASM.
- **Audio** : WAV, MP3, OGG, M4A, FLAC, AAC, WMA, Opus — moteur ffmpeg.wasm.
- **Vidéo** : MP4, WebM, MOV, MKV, AVI, FLV, OGV en entrée ⇄ les mêmes + GIF animé en
  sortie — moteur ffmpeg.wasm (partagé avec l'audio, chargé une seule fois par session).
- **Données** : CSV ⇄ JSON ⇄ XLSX via SheetJS (build patché, sans vulnérabilité connue).

## Déploiement

Le workflow `.github/workflows/deploy-pages.yml` déploie automatiquement `public/` à
chaque push sur **`web-converter`** (pas besoin de merger vers `main`, qui n'est qu'une
page d'accueil). Il applique aussi un cache-busting (`?v=<sha>`) sur les scripts/styles
pour que les navigateurs ne servent jamais une version périmée.

Prérequis côté dépôt (déjà fait, à titre de référence) :
- **Settings → Pages** → source **"GitHub Actions"**
- **Settings → Environments → github-pages → Deployment branches** → autoriser
  `web-converter` (sinon le déploiement échoue silencieusement avec une erreur de
  protection d'environnement)

Un second workflow (`bump-version.yml`) incrémente automatiquement `VERSION` à chaque
push.

## Développement local

Pas de build nécessaire :

```bash
npx serve public
```

## Structure du code

- `public/app.js` — interface (onglets, formats, glisser-déposer, progression, résultat)
- `public/convert.js` — conversion d'images (Canvas API + ImageTracer.js + heic2any + UTIF.js)
- `public/data.js` — conversion de données (CSV/JSON/XLSX)
- `public/ffmpeg-engine.js` — chargement partagé du moteur ffmpeg.wasm
- `public/audio.js` / `public/video.js` — conversion audio/vidéo
- `public/privacy.html` — politique de confidentialité
- `public/vendor/` — librairies vendorisées

## Pièges connus (déjà corrigés, pour référence)

- **`[hidden]` vs `display: flex`** : une règle CSS `.preview-row { display: flex }` a
  priorité sur l'attribut `hidden` natif — nécessite `.preview-row[hidden] { display: none }`
  explicite.
- **`<select>` désynchronisé au premier chargement mobile** : peupler les options via JS
  avant le premier paint pouvait laisser le picker natif incohérent. Fix : options
  statiques dans le HTML, JS seulement pour les changements déclenchés par l'utilisateur.
- **`canvas.toBlob()` fallback silencieux** : pour un format non supporté par le
  navigateur (ex. AVIF), certains navigateurs renvoient un PNG avec le mime-type demandé
  au lieu d'échouer. Détecté en comparant `blob.type` au mime attendu.
