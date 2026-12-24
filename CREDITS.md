# Görsel ve Ses Kaynakları

| Klasör | Paket / yapımcı | Lisans | Nasıl doğrulandı |
|---|---|---|---|
| `public/assets/run/cast` (kahramanlar, düşmanlar, efendiler, mermiler) | LuizMelo ve Ansimuz paketleri, Barbar için Helianthus Games; aşağıda tek tek | CC0, Barbar hariç (aşağıda) | Paket sayfaları ve paketlerin içindeki lisans dosyaları |
| `public/assets/run/plat` (geçit bölümleri) | Ansimuz, Pixel Frog ve 0x72, aşağıda | CC0 | Paket sayfaları ve lisans dosyaları |
| `public/assets/run/dungeon` | [16x16 DungeonTileset II](https://0x72.itch.io/dungeontileset-ii) — 0x72 | CC0 | Paket sayfası |
| `public/assets/run/fx`, `runes` | [Ninja Adventure](https://pixel-boy.itch.io/ninja-adventure-asset-pack) — Pixel-Boy ve AAA | CC0 | `run/fx/LICENSE-ninja-adventure.txt` |
| `public/assets/v2` | [Dungeon Crawl Stone Soup tiles](https://opengameart.org/content/dungeon-crawl-32x32-tiles) | CC0 | Klasördeki LICENSE.txt ve README.txt |
| `public/assets/v3` | [Pixel Crawler](https://anokolisa.itch.io/free-pixel-art-asset-pack-topdown-tileset-rpg-16x16-sprites) — Anokolisa | Oyunda serbest (ticari dahil); paket olarak satılamaz | Klasördeki Terms.txt. Oyunda köy evleri, köylüler, ağaçlar, örs ve kamp ateşi |
| `public/assets/v4` | [Tiny RPG Character Asset Pack](https://zerie.itch.io/tiny-rpg-character-asset-pack) v1.03b, ücretsiz sürüm — Zerie | Oyunda serbest (ticari dahil); yeniden dağıtılamaz | 49 dosyanın 49'u resmî ücretsiz sürümlerle aynıydı. Oyunda yalnız ok (`Arrow01`) |
| `public/assets/v5` | [Mystic Woods](https://game-endeavor.itch.io/mystic-woods) 2.2, ücretsiz sürüm — Game Endeavor | **Yalnız ticari olmayan proje**; yeniden dağıtılamaz | 33 dosyanın 33'ü resmî ücretsiz sürümle aynıydı. Oyunda yalnız toz parçacığı (`dust_particles_01.png`) |


## Kahramanlar, düşmanlar ve geçit bölümleri

Barbar dışında hepsi CC0. `scripts/generate-cast.mjs` ve `scripts/generate-platform.mjs` ham paketlerden (`assets-kaynak/karakter/`, git dışı) keser, ölçekler, bazılarını yeniden renklendirir. Geçidin girdap çizimi ve oda kapıları (`scripts/generate-doors.mjs`) kodla üretildi.

- Barbar (`berserker.png`, `plat_berserker.png`, `fx_b*.png`): [FREE Pixel art axe warrior animation set](https://helianthus-games.itch.io/axe-warrior) — Helianthus Games. CC0 değil; sayfadaki izin: kişisel ve ticari işlerde kullanılabilir, isim yazmak zorunlu değil. Uçan balta, zincir, kanca ve beceri simgeleri kendi çizimimiz (`scripts/generate-cast.mjs`).
- LuizMelo: [hero-knight](https://luizmelo.itch.io/hero-knight), [hero-knight-2](https://luizmelo.itch.io/hero-knight-2), [martial-hero](https://luizmelo.itch.io/martial-hero), [martial-hero-2](https://luizmelo.itch.io/martial-hero-2), [martial-hero-3](https://luizmelo.itch.io/martial-hero-3), [huntress](https://luizmelo.itch.io/huntress), [huntress-2](https://luizmelo.itch.io/huntress-2), [medieval-warrior-pack](https://luizmelo.itch.io/medieval-warrior-pack), [medieval-warrior-pack-2](https://luizmelo.itch.io/medieval-warrior-pack-2), [medieval-warrior-pack-3](https://luizmelo.itch.io/medieval-warrior-pack-3), [medieval-king-pack-2](https://luizmelo.itch.io/medieval-king-pack-2), [fantasy-warrior](https://luizmelo.itch.io/fantasy-warrior), [wizard-pack](https://luizmelo.itch.io/wizard-pack), [evil-wizard](https://luizmelo.itch.io/evil-wizard), [evil-wizard-2](https://luizmelo.itch.io/evil-wizard-2), [evil-wizard-3](https://luizmelo.itch.io/evil-wizard-3), [fire-worm](https://luizmelo.itch.io/fire-worm), [monsters-creatures-fantasy](https://luizmelo.itch.io/monsters-creatures-fantasy), [monsters-creatures-fantasy-2](https://luizmelo.itch.io/monsters-creatures-fantasy-2)
- Ansimuz (Luis Zuno): [GothicVania Legacy Collection](https://ansimuz.itch.io/gothicvania-patreon-collection), [Gothicvania Cemetery](https://ansimuz.itch.io/gothicvania-cemetery), [Sunny Land](https://ansimuz.itch.io/sunny-land-pixel-game-art)
- Pixel Frog: [Pixel Adventure 1](https://pixelfrog-assets.itch.io/pixel-adventure-1), [Kings and Pigs](https://pixelfrog-assets.itch.io/kings-and-pigs)
- 0x72: [16x16 DungeonTileset II](https://0x72.itch.io/dungeontileset-ii) (geçitteki altın ve sandık)

## Sesler ve müzik (`public/assets/run/sfx`, `public/assets/run/music`)

Hepsi OpenGameArt'tan, hepsi CC0. Oyundaki dosyalar bu kayıtlardan `scripts/build-sounds.mjs` ile kesilip karıştırıldı; hangi sesin hangi kayıttan geldiği `scripts/sound-spec.mjs` içinde.

- [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) — rubberduck
- [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) — rubberduck
- [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) — rubberduck
- [25 CC0 bang / firework SFX](https://opengameart.org/content/25-cc0-bang-firework-sfx) — rubberduck
- [30 CC0 SFX loops](https://opengameart.org/content/30-cc0-sfx-loops) — rubberduck
- [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) — rubberduck
- [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) — rubberduck
- [80 CC0 creature SFX](https://opengameart.org/content/80-cc0-creature-sfx) — rubberduck
- [80 CC0 creture SFX #2](https://opengameart.org/content/80-cc0-creture-sfx-2) — rubberduck
- [80 CC0 RPG SFX](https://opengameart.org/content/80-cc0-rpg-sfx) — rubberduck
- [15 vocal male strain/hurt/pain/jump sounds](https://opengameart.org/content/15-vocal-male-strainhurtpainjump-sounds) — qubodup
- [20 Sword Sound Effects (Attacks and Clashes)](https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes) — StarNinjas
- [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) — Kenney
- [51 UI sound effects (buttons, switches and clicks)](https://opengameart.org/content/51-ui-sound-effects-buttons-switches-and-clicks) — Kenney
- [Battle Sound Effects](https://opengameart.org/content/battle-sound-effects) — Ogrebane
- [Swishes Sound Pack](https://opengameart.org/content/swishes-sound-pack) — artisticdude
- [Monster Sound Effects Pack](https://opengameart.org/content/monster-sound-effects-pack) — Ogrebane
- [Monster Sound Effects 2](https://opengameart.org/content/monster-sound-effects-2) — Ogrebane
- [Monster Sound Pack, Volume 1](https://opengameart.org/content/monster-sound-pack-volume-1) — Ogrebane
- [Monster or beast sounds](https://opengameart.org/content/monster-or-beast-sounds) — pauliuw
- [Monster snarls](https://opengameart.org/content/monster-snarls) — Darsycho
- [Zombies Sound Pack](https://opengameart.org/content/zombies-sound-pack) — artisticdude
- [RPG Sound Pack](https://opengameart.org/content/rpg-sound-pack) — artisticdude
- [demon voice](https://opengameart.org/content/demon-voice) — Tim Rockk
- [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) — qubodup
- [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) — TinyWorlds
- [Platformer Sounds: Terminal, Interaction, Door, Shots, Bang and Footsteps](https://opengameart.org/content/platformer-sounds-terminal-interaction-door-shots-bang-and-footsteps) — yd
- [Medieval sound effects - Weapon Textures](https://opengameart.org/content/medieval-sound-effects-weapon-textures) — MedicineStorm
- [grunts of male death and pain](https://opengameart.org/content/grunts-male-death-and-pain) — thebardofblasphemy
- [coin sounds](https://opengameart.org/content/coin-sounds) — syncopika
- [Teleport Spell](https://opengameart.org/content/teleport-spell) — Ogrebane
- [Magic Spell SFX](https://opengameart.org/content/magic-spell-sfx) — JaggedStone
- [Victory Fanfare Short](https://opengameart.org/content/victory-fanfare-short) — cynicmusic
- [Win sound effect](https://opengameart.org/content/win-sound-effect) — Listener
- [Wind](https://opengameart.org/content/wind) — IgnasD
- [Dungeon Ambience](https://opengameart.org/content/dungeon-ambience) — yd
- [Dark Cavern Ambient](https://opengameart.org/content/dark-cavern-ambient) — Paul Wortmann
- [Forest Ambience](https://opengameart.org/content/forest-ambience) — TinyWorlds
- [Ambient Bird Sounds](https://opengameart.org/content/ambient-bird-sounds) — isaiah658
- [Town Theme RPG](https://opengameart.org/content/town-theme-rpg) — cynicmusic
- [Medieval: The Bard's Tale](https://opengameart.org/content/medieval-the-bards-tale) — RandomMind
- [Dark Shrine Loop](https://opengameart.org/content/dark-shrine-loop) — qubodup
- [Battle Theme A](https://opengameart.org/content/battle-theme-a) — cynicmusic
- [RPG Battle Theme II](https://opengameart.org/content/rpg-battle-theme-ii) — CleytonKauffman
- [Medieval: Battle](https://opengameart.org/content/medieval-battle) — RandomMind
- [Boss Battle Music](https://opengameart.org/content/boss-battle-music) — SubspaceAudio
- [The Field Of Dreams](https://opengameart.org/content/the-field-of-dreams) — pauliuw
- [Snowfall](https://opengameart.org/content/snowfall) — Kistol
- [Village Ruins](https://opengameart.org/content/village-ruins) — isaiah658
- [5 Chiptunes (Action)](https://opengameart.org/content/5-chiptunes-action) — SubspaceAudio
- [Crow caw](https://opengameart.org/content/crow-caw) — zeroisnotnull
- [Crow](https://opengameart.org/content/crow) — fvcalderan
- [Crows singing](https://opengameart.org/content/crows-singing) — IgnasD
- [Female Hurt Grunts & Groans](https://opengameart.org/content/female-hurt-grunts-groans) — Nocturnal_Vanguard
- [Female RPG Voice Starter Pack](https://opengameart.org/content/female-rpg-voice-starter-pack) — cicifyre
- [SkeletonSFXShortPack](https://opengameart.org/content/skeletonsfxshortpack) — Colodical
- [Bones 2](https://opengameart.org/content/bones-2) — AntumDeluge
- [Bones rattle](https://opengameart.org/content/bones-rattle) — congusbongus
- [Ghost breath](https://opengameart.org/content/ghost-breath) — qubodup
- [Freeze Spell](https://opengameart.org/content/freeze-spell-0) — artisticdude
- [Ice breaking/shattering](https://opengameart.org/content/ice-breakingshattering) — IgnasD
- [Ice spells](https://opengameart.org/content/ice-spells) — bart
- [Wolf Monster Sound](https://opengameart.org/content/wolf-monster-sound) — CaveboyTup
- [Dog Snarl Grunt Grumble](https://opengameart.org/content/dog-snarl-grunt-grumble) — qubodup
- [Mutant Frog](https://opengameart.org/content/mutant-frog) — AntumDeluge
- [Frog Croaks](https://opengameart.org/content/frog-croaks) — EZduzziteh
- [Cat Purr & Meow](https://opengameart.org/content/cat-purr-meow) — Kerzoven
- [Spell sounds](https://opengameart.org/content/spell-sounds) — HaelDB
- [Cure Magic](https://opengameart.org/content/cure-magic) — Someoneman
- [Portal sound](https://opengameart.org/content/portal-sound) — IgnasD
- [open chest SFX](https://opengameart.org/content/open-chest-sfx) — Oiboo
- [Horse Trotting](https://opengameart.org/content/horse-trotting) — EZduzziteh
- [Small Dino Raspy Calls](https://opengameart.org/content/small-dino-raspy-calls) — CaveboyTup
- [25 sounds from Avalanche minigame](https://opengameart.org/content/25-sounds-from-avalanche-minigame) — fvcalderan
- [orc voice](https://opengameart.org/content/orc-voice) — Tim Rockk
- [Fantasy Accessory SFX Library](https://opengameart.org/content/fantasy-accessory-sfx-library) — Vehicle
