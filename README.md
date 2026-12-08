# val-emotes-data

Free companion resource for **val-emotes**: custom animations and props (`stream/`),
the emote catalog (`emotes.lua`), animated previews (`previews/`), and animal
emote compatibility (`animal_compat.lua`).

## Install

1. Click **Code → Download ZIP** (or `git clone https://github.com/MrEvilGamer/val-emotes-data.git`).
2. Extract it into your server's `resources/` directory and **rename the folder**
   from `val-emotes-data-master` to **`val-emotes-data`** (make sure `fxmanifest.lua`,
   `emotes.lua`, `previews/`, and `stream/` are directly inside `resources/val-emotes-data/`).
3. In `server.cfg`, start it **before** `val-emotes`:
   ```cfg
   ensure val-emotes-data
   ensure val-emotes
   ```
4. Run `refresh` and restart your server.

## Exports

- `exports['val-emotes-data']:GetEmotes()` — returns all emote categories (`Walks`, `Dances`, `Emotes`, `Expressions`, `Props`, `Shared`, `Animals`).
- `exports['val-emotes-data']:GetCategory(name)` — returns a single category array.
- `exports['val-emotes-data']:GetCompatibility(model)` — returns animal ped compatibility rules for a model hash.
- `exports['val-emotes-data']:GetPreviewBase()` — returns the NUI preview base URLs for this resource.

## Credits & license

Trimmed fork of [rpemotes-reborn](https://github.com/alberttheprince/rpemotes-reborn)
(`stream` folder unchanged; `emotes.lua` adapted from `client/AnimationList.lua`;
`animal_compat.lua` adapted from `shared/ModelCompat.lua`).

- **Animation creators:** -EcLiPsE-, 41anims, Amnilka, BoringNeptune,
  BzZziEmotes, CMGMods, Chocoholic Animations, CrunchyCat Poses,
  DRX Animations, Dark Animations, Destiny Customs, Dollie Mods,
  EnchantedBrwny, Genesis Mods, HeySlickThatsMe, LadyyShamrockk, LittleSpoon,
  Mads, MissSnowie, Molly Emotes, MrWitt, Pazeee, Prue, Pupppy,
  Queen Sisters Animations, Sapphire Mods, Soomey, Souris Emotes,
  Struggleville, VNSI anims, WolfSquare Emotes, corbs, noidleanimations,
  ultrahacx.
- **Prop creators:** Brummiee, BzzziProps, CandyApple, Crowded1337, EP,
  KayKayMods, Knjgh, NattyLollipops, PNWParksFan, PataMods,
  Scully, UltraRingCase, vedere, FalseHopeDesigns, SMGMissy, and the rpemotes-reborn team.

Licensed under [GNU GPL v3.0](license). Animations and props belong to their
respective creators and must remain free.
