## 7. Building the game

File > Build Settings: game name, output folder, realms (the first is the startup realm; **a realm the game loads at run time
must be ticked to be packed**: `.drealm` and `.dscene` files are listed), window size/fullscreen,
VSync, development build (F1 overlay), include all models (for `Instantiate` by path), max texture size.
File > Build Game cooks every referenced asset to engine formats (models DZMD, textures BC7 DDS with mipmaps,
cached), compresses and encrypts them into `Content.dpak` (AES-256-GCM, key unique to each build, stamped into
the exe), builds the scripts in release mode and packs them too (loaded from memory, never on disk). Output:
`Builds/<Game>/<Game>.exe` + `Content.dpak` + the C++ runtime DLLs. No source asset or script ships.
Command line: `TyrEditor.exe --build path\to\Game.tyr` (log in `Logs/Build.log`).
