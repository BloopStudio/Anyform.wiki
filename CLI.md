# CLI

Branche : [`cli-converter`](https://github.com/TheDEMON78/Anyform/tree/cli-converter)

Outil en ligne de commande, basé sur `sharp` (images), `potrace` (vectorisation SVG),
`heic-convert` (décodage HEIC/HEIF), `SheetJS` (données) et `ffmpeg-static` (audio/vidéo,
binaire statique installé automatiquement — aucune install système requise).

## Installation

**Pas publié sur npm** — installation depuis le dépôt :

```bash
git clone --branch cli-converter https://github.com/TheDEMON78/Anyform.git anyform-cli
cd anyform-cli
npm install
npm link   # rend la commande `anyform` disponible globalement (optionnel)
```

## Utilisation

```bash
anyform image.svg -t png
anyform *.png -t webp -o ./out --quality 80
anyform photo.jpg -t svg
anyform photo.heic -t png
anyform data.csv -t xlsx
anyform musique.wav -t mp3
anyform clip.mov -t mp4
anyform photo.jpg -c -l strong
anyform clip.mp4 --compress --level light -o ./out
```

Sans `npm link`, remplacer `anyform` par `node bin/anyform.js`.

Le type de fichier (image / données / audio / vidéo) est détecté automatiquement à
partir de l'extension.

### Options

| Option | Description |
| --- | --- |
| `-t, --to <format>` | Format de sortie (incompatible avec `-c`) |
| `-c, --compress` | Compresse sans changer de format, au lieu de convertir (incompatible avec `-t`) |
| `-l, --level <level>` | Niveau de compression : `light`, `medium` (défaut), `strong` |
| `-o, --out-dir <dir>` | Dossier de sortie (par défaut : à côté du fichier source) |
| `-q, --quality <number>` | Qualité pour jpg/webp/avif (conversion) |
| `-d, --density <number>` | DPI utilisé pour rasteriser un SVG en entrée |

Il faut préciser exactement l'une des deux options `-t` ou `-c`.

## Compresseur

Comme sur le web et l'app de bureau, `-c/--compress` réduit la taille d'un fichier **sans
changer son format**, avec trois niveaux (`light`/`medium`/`strong`). Le fichier compressé
est écrit avec le suffixe `-compresse`.

- **Images** — PNG, JPG, WebP, **GIF** via `sharp` : quality réduite pour JPG/WebP,
  redimensionnement pour PNG/GIF. Contrairement au web/à l'app de bureau (Canvas, qui ne
  sait pas encoder GIF dans Chromium), `sharp` sait ré-encoder du GIF côté CLI — mais ne
  sait pas encoder de BMP, qui est donc exclu du Compresseur ici aussi. HEIC/HEIF est
  décodé puis compressé en PNG.
- **Vidéo** — MP4, WebM, MOV, MKV, AVI, FLV, OGV via `ffmpeg-static`, CRF/qscale réduit sur
  le même codec/conteneur d'origine, audio non retouché (`-c:a copy`).

## Formats supportés

- **Images** — entrée : SVG, PNG, JPG, WebP, GIF, BMP, TIFF, AVIF, ICO, **HEIC/HEIF**.
  Sortie : PNG, JPG, WebP, TIFF, GIF, AVIF, ICO, SVG (vectorisation via potrace).
- **Données** : CSV ⇄ JSON ⇄ XLSX.
- **Audio** : WAV, MP3, OGG, FLAC, AAC, M4A, WMA, Opus.
- **Vidéo** : MP4, WebM, MOV, AVI, MKV, FLV, OGV.

Le support HEIC/HEIF a été ajouté après coup pour rattraper le web et l'app de bureau
(qui l'avaient depuis le début via `heic2any`) — `heic-convert` utilise la même approche
(libheif compilé en WebAssembly), donc pas de dépendance système ni d'étape de
compilation native à l'installation.

## Structure du code

- `bin/anyform.js` — interface en ligne de commande (détection de type, routage)
- `lib/convert.js` — conversion d'images (sharp + potrace + heic-convert)
- `lib/data.js` — conversion de données (SheetJS)
- `lib/media.js` — conversion audio/vidéo (ffmpeg-static)

## Versioning

Le patch de `package.json` est incrémenté automatiquement à chaque push sur
`cli-converter` (workflow `bump-version.yml`).
