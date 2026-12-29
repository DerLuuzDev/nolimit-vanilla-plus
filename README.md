# NoLimit Vanilla+ – Resource Pack (Minecraft 26.3)

Reparierte Version des Resource Packs **NoLimit Vanilla+** für Minecraft **26.3** (Pack-Format `97.1`).

## Download

Direktlink (GitHub Release):

```
https://github.com/DerLuuzDev/nolimit-vanilla-plus/releases/download/26.3/NoLimit-Vanilla-Plus-26.3.zip
```

SHA1:

```
e00b76fc5f46f99b464ea9f31cf0fb6da66b0cc1
```

## Als Server-Resource-Pack (Auto-Download beim Joinen)

In der `server.properties` des Servers eintragen:

```properties
resource-pack=https://github.com/DerLuuzDev/nolimit-vanilla-plus/releases/download/26.3/NoLimit-Vanilla-Plus-26.3.zip
resource-pack-sha1=e00b76fc5f46f99b464ea9f31cf0fb6da66b0cc1
require-resource-pack=true
resource-pack-prompt={"text":"NoLimit Vanilla+ 26.3 wird benötigt","color":"gold"}
```

Den Server danach neu starten. Spieler laden das Pack beim Joinen automatisch herunter.

## Änderungen gegenüber dem alten Pack

- `pack.mcmeta` auf Format `97.1` (Minecraft 26.3) aktualisiert.
- Alten `atlases/blocks.json`-Override entfernt (26.3 nutzt eigene Atlanten für Blöcke, Items, Truhen usw.).
- `font/default.json` um die 26.3-Standard-Font-Provider ergänzt (normale Schrift wieder vollständig).
- Sign-Item-Modelle auf 26.3-Texturen umgestellt.
- Boot-, Chest-Boat-, Hanging-Sign- und End-Crystal-Item-Modelle auf die 26.3-Vanilla-Modelle umgestellt.
- Crossbow-, Shield- und Mace-in-Hand-Modelle korrigiert.
- Overlay-Ordner (`overlay_53`-Inhalte) in `assets/` übernommen und alte Overlays entfernt.
