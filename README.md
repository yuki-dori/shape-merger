# Shape Merger by Yuki

Merge Second Life shape files: pick sliders or whole groups (head, nose, mouth, etc.)
from Shape 2 and keep the rest from Shape 1. Works with Firestorm and Aurora exports.

Everything runs on your PC. The app blocks all network access and only reads the two
shape files you open and writes the merged file you download.

You can use the webtool: https://yuki-dori.github.io/shape-merger/

Or use the windows apps as described below.

## Get the Windows app (no local build needed)

1. Create a free GitHub account and a new repository.
2. Upload the contents of this folder to it (including the hidden `.github` folder).
3. Open the **Actions** tab. The "Build Windows app" run builds automatically (about 5 minutes).
4. Open the finished run and download **shape-merger-windows** from "Artifacts".
   It contains:
   - `Shape Merger Setup x.x.x.exe`: installer
   - `Shape Merger x.x.x.exe`: portable, runs without installing

Windows may show an "unknown publisher" warning. Click "More info", then "Run anyway".

## Settings

The slider groups are built in (from Firestorm's `avatar_lad.xml`). If your viewer's
groups differ, open **Settings** in the app and load a different `avatar_lad.xml`.
"Use built-in groups" switches back.

## Run it during development

Requires Node.js. Then run `npm install` and `npm start`.
