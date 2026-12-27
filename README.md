# Où sont mes cadeaux ? — version web

Build web (Godot 4.7.2, export « Web iPhone ») de l'application, hébergé par GitHub Pages.
Jouer : https://blanka-sf4.github.io/ou-sont-mes-cadeaux/

Ce dépôt ne contient que les fichiers buildés (index.html, index.js, index.wasm, index.pck et icônes).
Le code source du projet Godot est dans le dépôt privé local « pere noel ».

## Redéployer une nouvelle version

1. Exporter : `godot --headless --path godot --export-release "Web iPhone" export/index.html`
2. Copier dans ce dépôt : `index.html index.js index.wasm index.pck index.manifest.json index.offline.html index.service.worker.js index.audio.worklet.js index.audio.position.worklet.js index.png index.icon.png index.144x144.png index.180x180.png index.512x512.png index.apple-touch-icon.png`
3. `git add -A && git commit -m "..." && git push` — Pages rebuilde automatiquement (~2 min).
