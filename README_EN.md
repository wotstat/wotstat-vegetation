### | [RU](./README.md) | EN |

> [!IMPORTANT]
> The mod is currently **allowed on both Lesta and Wargaming**.
>
> **Lesta:** the developers have confirmed that the mod does not violate the game rules, but continue to monitor its use.
>
> **Wargaming:** the developers have also confirmed that the mod does not violate the game rules, but will closely monitor its use.
>
> If the developers' position changes, I will update this page. Current rules: [Lesta](https://tanki.su/ru/content/guide/ban/nonusefulmods/) · [Wargaming](https://worldoftanks.eu/en/content/guide/fair-play/prohibited-mods/).

The mod does not change vegetation transparency; it adds newly generated objects that did not previously exist.

# WotStat Vegetation

A mod for displaying vegetation camouflage collisions used in the spotting system. It allows you to study their placement, shape, and behavior, investigate "holes" in bushes, and understand unexpected spotting situations.

> [!NOTE]
> The mod works only in `Replays` and `Training Battles`. In competitive modes — Random, Clan, and Team Battles — the mod will not work.

![Demo](.github/assets/demo-1.jpeg)

> At the game developers request, I closed the source code for this mod to reduce the risk of it being used for unintended purposes. The mod itself is compiled into a secure binary `pyd` file, which is much harder to analyze than a regular `Python` mod.

## Installation

1. Download the mod file [`wotstat.vegetation_1.0.0.wotmod`](https://github.com/wotstat/wotstat-vegetation/releases/latest).
2. Place it in the `WoT/mods/{CURRENT_GAME_VERSION}/` folder.

## Usage

* `F2` - Show/Hide vegetation collisions.
* `F3` - Show/Hide only camouflage collisions.

### Collision Color Meaning

The collision color depends on its camouflage properties:

* `Green` - adds 50% camouflage.
* `Yellow` - adds 25% camouflage; usually trees without foliage.
* `Red` - the collision does not provide camouflage but exists in the game; usually grass and trees far beyond the map boundaries. The same tree can be either camouflaging or not, this parameter is determined individually for each instance.

### Local Map Viewing

The mod is compatible with [WotStat Map Viewer](https://github.com/wotstat/wotstat-map-viewer) for viewing maps locally. Simply install the mod, and its settings will appear in the viewer options.

![Demo](.github/assets/map-viewer-integration.png)

## Examples

![Demo](.github/assets/demo-2.jpeg)

![Demo](.github/assets/demo-4.jpeg)

![Demo](.github/assets/demo-3.jpeg)

![Demo](.github/assets/demo-5.jpeg)
