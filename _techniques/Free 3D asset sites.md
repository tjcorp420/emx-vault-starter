# Free 3D asset sites

Free models, textures and HDRIs for this game and future ones. From a TikTok slideshow you saved on 2026-10-27 ("8 free 3D asset sites for your vibe-coded game", @slavariuus: https://www.tiktok.com/t/ZTfgwDXxF/). Summaries and scores are the slideshow's, written up by Claude; the web addresses are each site's usual home page, added by Claude.

**Your rule since 2026-11-04: licences don't block use, but note where each asset came from** (see Crossfire Decisions). The licence meanings below still help you know what you're taking on. CC0 means free for anything, no credit needed. CC-BY means you must credit the author. GPL is a poor fit for game assets.

| Site | What it has | Licence | Their score |
|---|---|---|---|
| [Kenney](https://kenney.nl) | 60,000+ assets that all match each other: cities, cars, dungeons, UI | CC0, no credit needed | 10/10 |
| [Poly Haven](https://polyhaven.com) | About 990 HDRIs, 860 textures and 520 models; one HDRI can light a whole scene | CC0 | 9/10 |
| [ambientCG](https://ambientcg.com) | 2,000+ materials and 430+ HDRIs, with a free API (an agent can fetch textures itself) | CC0 | 8/10 |
| [Quaternius](https://quaternius.com) | Low-poly packs of rigged, animated characters, walk cycles included | Free for commercial games, no credit; don't resell the assets | 8/10 |
| [KayKit](https://kaylousberg.com) (Kay Lousberg) | Stylized low-poly characters, dungeons and props (e.g. the Adventurers character pack) | CC0, fine for commercial games | 7/10 |
| [cgbookcase](https://www.cgbookcase.com), [3DTextures.me](https://3dtextures.me), [ShareTextures](https://www.sharetextures.com) | Real-world textures (dirt, rust, manholes…) | cgbookcase and 3DTextures.me are CC0; ShareTextures is CC0-based but bans re-uploading | 6/10 |
| [Sketchfab](https://sketchfab.com) | The biggest 3D library, free downloads in glTF; the paid store moved to Epic's Fab | Every model has its own licence; filter by licence | 5/10 |
| [OpenGameArt](https://opengameart.org) | A huge free library uploaded by anyone | Mixed: CC0, CC-BY, GPL; read each one | 4/10 |

The last slide was an ad for the poster's own tool (ardor.cloud). It's not an asset site.

## Using them in our Roblox games

- **Models:** import as FBX or OBJ (glTF can go through Blender first) with Studio's 3D importer. That's an upload, so the import steps are yours (see the Studio imports note in Claude's memory).
- **Textures and HDRIs:** use them as SurfaceAppearance or MaterialVariant maps. Roblox has no HDRI skyboxes, so an HDRI is only useful as a reference for lighting.
- **Best first picks for EMX Crossfire RBX:** Kenney (props, city kit for Crash Court-style maps), Poly Haven and ambientCG (realistic PBR materials for the depot), Quaternius (animated placeholder characters and zombies).

## VFX: ProductionCrate (FootageCrate)

You, 2026-11-04: "HERE IS A SITE U CAN DOWNLOAD VFX FROM HERE AND USE THEM OR USE THEM FOR REFRENCE": https://www.productioncrate.com/vfx/visual-graphics

- **What it has (read from that page by Claude):** hologram signs, HUD targeting elements, rain, rain ripples and splashes, ground mist, sparks, embers, explosions, blood hits, magic and energy effects, tornadoes.
- **Downloads (its Q&A page):** a free account gets 5 a day from the free libraries. Pro gets up to 50 a day and everything. Its home page lists ProRes, MP4 and PNG sequences.
- **Who does what:** Claude can study previews any time. You sign in and download, because Claude can't make accounts or enter passwords. Claude then scans the files and converts them.
- **Using them in games:** these are video clips, not game effects. A short clip becomes a sprite sheet: a Roblox ParticleEmitter flipbook, or a sheet in the browser game. Not tried yet with these files, so quality and cost are unknown.
- **Researched 2026-11-05:** see below.

### What we can get from ProductionCrate (Claude's research, 2026-11-05, public pages only)

**Rules, from its terms and Q&A:**
- Video games (mobile and desktop) are allowed, for commercial use, with no credit needed.
- Don't redistribute the files themselves or put them on public repositories, and they can't be used to train AI.
- Its download page says "AI/LLM or bot downloads violate our Terms". **So you download by hand. Claude must not download from it, even signed in.** Claude can convert what you've saved.
- Free accounts: 5 a day. Pro: up to 50 a day, listed at $49.00 a month, and page text mentions a 14-day trial. Its terms say to stop using and delete elements when the licence ends: read that before paying for Pro. Not checked further.

**Formats on a download page:** a 4K clip came as ProRes (61 MB), H264 MP4 and a PNG sequence zip (95 MB). The MP4 is a "Blend BG" version, so its background is black.

**For games:** a Roblox flipbook is at most an 8 x 8 grid, so about 64 frames at 128 px each on a 1024 sheet. 4K is far more than we need. Not tried yet.

**On its free list (first 21 shown at footagecrate.com/search/free):** Sparks Burst Ground Wide 4; Slow Motion Embers Hit 14, 15, 16; Mini Blood Explosion 10, 16; Body Blood Explosion 7a; (4K) Dust Explosion Foreground Small 1; (4K) Missile Flying Wide 4, 12; Looping Harpoon Side Loop Fast; Looping Sparrow Side Loop Fast; Meteor Across Sky 1; Nuclear Explosion 1; Tornado Twister Small 2; Shooting Flare 21, 22, 23; Shooting Stars 1; (4K) Modern Hud 02; (4K) Modern HUD Microchip 1.

**Others seen, free or Pro not confirmed:** Muzzle Flash 6 Point and Pistol sets, Gunfire Smoke Puff by angle, Magic Energy Burst in colours, Ground Shatter, Wall Cracks, Destruction Debris, Ground Accent Sparks, Stun, Smoke and M67 Grenade, Real Rain Ripples, Raindrop Splash, Heavy Rain, Fire Burning Surface, Sci Fi Hologram Sign, Modern Hud, Looping Radar.

**Beyond VFX:**
- Sounds (MP3, WAV): Guns Firing, Gun Handling, Bullet, Ricochet; lock-n-load, mechanical, electricity, impacts; sci-fi Machinery, Weapons Firing, Glitches, Charge Ups + Downs. A good fit for your "mechanical or sci-fi" sound rule.
- GraphicsCrate (transparent pictures, could be decals): bullet holes, cracks, scorch marks, blood splatter, building damage, signs, walls and fencing, skies, textures.
- RenderCrate (lists Blender): models for urban, apocalypse, debris, weapons, vehicles, tech; materials for metal, dirt, architecture, terrain; skies. Whether it has shipping containers wasn't checked.

**Roblox note (Claude's):** realistic blood can affect a game's Roblox maturity label. Check before using the blood clips.

## High-quality sites and Sketchfab searches (2026-11-05)

Claude's suggestions from memory, not checked site by site. The user asked for places as good as Sketchfab, not Kenney. Check prices and file formats on the site.

**Best match:** Fab. It now carries a lot of Sketchfab's store. Check for GLB or FBX before downloading, because some items only come as Unreal or Unity packs.

| Site | Good for |
|---|---|
| Fab | Whole environment packs, and Megascans for realistic rocks and ground |
| CGTrader | Single props, buildings, weapons, vehicles (free and paid) |
| TurboSquid | The same, with a big catalogue (mostly paid) |
| Poly Haven | Free realistic textures, skies and some props |
| ambientCG | Free textures for walls, ground and metal |
| BlenderKit | Models and materials right inside Blender |
| itch.io | Stylised packs from small artists (search "3D assets") |
| Mixamo | Free character animations |

**Sketchfab searches.** Turn on the Downloadable filter, and add "game ready" or "low poly".
- **Crossfire, Ember Street:** Moroccan street, market stalls, souk, Middle Eastern building
- **Crossfire, Havana:** Havana street, colonial building, Cuban car
- **Crossfire, Galleon:** pirate ship, shipwreck, wooden dock, cannon
- **Crossfire, Millbrook:** English village, countryside house, stone wall
- **Crossfire, The Dock:** shipping container, forklift, port crane, cargo
- **Crossfire, Zombies:** abandoned building, barricade, rubble, wrecked car
- **Freebuild:** stylized pickaxe, stylized building kit, fantasy scepter
- **Any map:** modular building kit, street props, FPS map

**Fully made maps.** Use them for the look and the pieces, not to drop straight in. They rarely play well as shooter layouts and are often too heavy for Roblox. Modular kits and prop packs usually go further, because our layouts stay and the art gets better.

**Before downloading**
- **Size:** about 20,000 triangles or fewer per piece, textures around 1024. Bigger files need cutting down first.
- **Format:** GLB or FBX is easiest.
- **Source note:** save the link to each model. Under the user's rule the licence doesn't have to be clean, but a stolen game's model could still get taken down, so don't use those for anything recognisable.
- **Where they go:** the EMX Drop folder, then tell the game's chat which map they're for.
