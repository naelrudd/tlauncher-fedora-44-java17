# Player Setup Guide — TLauncher on Fedora 44

Everything learned the hard way, condensed for other players. Companion to [`guide.md`](./guide.md) (install/Java) and [`README.md`](./README.md) (quick start).

## Version matrix (tested 2026-08-17)

| TLauncher version | WASD | Mods | Shaders | Notes |
|---|---|---|---|---|
| **26.2** (vanilla) | ✅ | ❌ | OptiFine via TLauncher | Reliable fallback |
| **Forge 26.2** ("me") | ❌ A/S/D dead | ✅ Forge | ❌ | TLauncher patched-Forge bug — W works, chat works, keybinds clean, mods irrelevant. **Not fixable via config.** |
| **fabric 26.2** | ✅ | ✅ Fabric | ⚠️ see below | Recommended for mods |
| 26.2-forge-65.1.0 (official installer) | untested | ✅ | ❌ | TLauncher re-encodes it as its own version ("fix") and may re-manage mods |

**Rule of thumb:** if you want mods on 26.2, use **Fabric**. Forge builds from TLauncher have the A/D/S movement bug.

## Launching

- Always launch TLauncher from the start-menu shortcut (`Super` → TLauncher) — it sets `env -u WAYLAND_DISPLAY`, which fixes the GLFW Wayland crash:
  ```
  GLFW error before init: [0x1000C]Wayland: The platform does not provide the window position
  ```
- TLauncher GUI launches are fine too, but game crashes on Wayland without the env var.

## Java setup

- **Launcher (TLauncher):** Java 17 Temurin — `/usr/lib/jvm/java-17-temurin-jdk/bin/java` (see guide).
- **Game (MC 26.2):** must run on **Java 25**. The version JSON ships Java-25 flags (`--sun-misc-unsafe-memory-access=allow`, `--enable-native-access=ALL-UNNAMED`, `-XX:+UseCompactObjectHeaders`) — Java 17 rejects them with `Unrecognized option`.
- Do NOT add a custom Java entry in TLauncher settings (Settings → Java) unless you clear the **arguments** field — TLauncher can persist the placeholder text `Standard arguments will be added after the Java selection.` as real JVM args, producing:
  ```
  Error: Could not find or load main class Standard
  ```
  Fix: edit `~/.tlauncher/minecraft_tlauncher_java_config.json` → set `"args": []` (or delete the entry).

## Fabric 26.2 mod stack (current working set)

Game dir: `~/.minecraft/versions/fabric 26.2/`

| Mod | Purpose |
|---|---|
| fabric-api-0.157.0+26.2 | Required library |
| sodium-fabric-0.9.1+mc26.2 | Performance (do NOT use 0.9.2-alpha.x with iris) |
| collective-26.2.0-8.39 | Serilum library |
| FallingTree-26.2-25 | Tree breaking |
| oreharvester-26.2.0-1.6 | Vein mining |
| infinitetrading-26.2.0-5.0 | Infinite villager trades |
| infinite-inventory-1.3.0-mc26.2 | Infinite inventory |

### Shaders (iris) — currently broken on 26.2

Iris 1.11.2 (2026-07-08) + Sodium 0.9.1 were built for the pre-2026-08-12 26.2 client. After the client patch they crash with mixin errors:

```
Mixin transformation of net.caffeinemc.mods.sodium.client.render.chunk.region.RenderRegionManager failed
InjectionError: Critical injection failure: Redirector iris$forceClear ... failed injection check, (0/1) succeeded.
```

Options:
- **Wait** for updated iris/sodium builds for the patched 26.2 (check Modrinth).
- Use **sodium alone** (no shaders) — works now.
- Use **26.1** for shaders: iris 1.11.3+26.1 exists and is newer (but Serilum 26.2 mods won't load on 26.1).

Also: if you have both iris and a standalone sodium that iris rejects, the loader error looks like:
```
Replace mod 'Sodium' (sodium) 0.9.2-alpha.4+mc26.2 with any 0.9.x version compatible with iris 1.11.2
```

### Worlds / saves

Each version dir has its own `saves/`. To carry a world over:

```bash
cp -r ~/.minecraft/saves/nael\ 1 "/home/USER/.minecraft/versions/fabric 26.2/saves/"
```

## Serilum mod quick configs (edit with game closed)

Game dir config: `~/.minecraft/versions/fabric 26.2/config/`

### OreHarvester (`oreharvester.json5`)

- Activation is **sneak-based**, not a keybind: `"oreHarvestWithoutSneak": false` means you must hold **Shift** while mining to harvest the whole vein.
- Want it always on: `"oreHarvestWithoutSneak": true`.
- Durability: `"loseDurabilityPerHarvestedOre": true` + `"loseDurabilityModifier": 1.0` → each ore costs 1 durability; set modifier to `0.1` for 10 ore per durability.
- Big veins mine slower when `"increaseHarvestingTimePerOre": true` — disable for speed.
- Pickaxe blacklist: `config/oreharvester/harvestable_pickaxe_blacklist.txt`.

### FallingTree (`fallingtree.json`)

- `breakMode: "INSTANTANEOUS"`, `detectionMode: "WHOLE_TREE"`, `maxScanSize: 500`.
- Whole tree breaks instantly when you mine the base log. No keybind.
- `treeBreaking: false` to disable entirely.

## Movement keys dead checklist (A/S/D don't move, W works, chat works)

1. Check Controls → Debug section for keybinds on A/D/S → rebind or clear them.
2. `Reset Key Binds` — if defaults are the conflict, reset won't help.
3. Still broken on Forge → it's the TLauncher patched-Forge bug → use **Fabric**.
4. Confirm with bind capture: Controls → Left → press A → if it shows `A`, the game receives the key fine.

## Random gotchas

- TLauncher auto-manages mods for its versions (renames jars to `.jar.deactivation`, may re-add sodium). Re-check the `mods/` dir after version updates.
- TLauncher re-encodes external versions into its own version dirs (e.g. official Forge install became a version called "fix") — expect surprises there.
- Crash `Window resize` + `NPE this.gui` during launch = fullscreen race — set `minecraft.fullscreen=false` in `~/.tlauncher/tlauncher-2.0.properties`.
- Crash `Render Frame` / `NPE this.player` right after world join = transient world-load race — retry, avoid alt-tab during load.
