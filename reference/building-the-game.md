## 7. Building the game

File > Build Settings: game name, output folder, realms (the first is the startup realm; **a realm the game loads at run time
must be ticked to be packed**: `.drealm` and `.dscene` files are listed), window size/fullscreen,
VSync, development build (F1 overlay), include all models (for `Instantiate` by path), max texture size.
In the editor, images of 1024 x 512 pixels and more (sides a multiple of 4) are compressed to BC7 in the background the first time they
load and read from `%LOCALAPPDATA%/Tyr/TextureCache` after that: a quarter of the GPU memory, no decoding. The key is the file's
content, so an edited image is made again; at most 4 GB is kept, the least used go first; deleting the folder is safe. Normal maps too
noisy for it, 16-bit heights and small images stay as they are.

File > Build Game cooks every referenced asset to engine formats (models DZMD, textures BC7 DDS with mipmaps,
cached), compresses and encrypts them into `Content.dpak` (AES-256-GCM, key unique to each build, stamped into
the exe), builds the scripts in release mode and packs them too (loaded from memory, never on disk). Output:
`Builds/<Game>/<Game>.exe` + `Content.dpak` + the C++ runtime DLLs. No source asset or script ships.
Command line: `TyrEditor.exe --build path\to\Game.tyr` (log in `Logs/Build.log`).
