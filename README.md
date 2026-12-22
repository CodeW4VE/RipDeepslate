# RipDeepslate

[![Release](https://img.shields.io/github/v/release/CodeW4VE/RipDeepslate?label=release)](https://github.com/CodeW4VE/RipDeepslate/releases)
![Minecraft](https://img.shields.io/badge/minecraft-1.21%20to%2026.3-62B47A)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Deepslate mines at the same speed as stone with a netherite pickaxe. With Efficiency V and Haste II it breaks instantly.

![Mining deepslate with a netherite pickaxe, with no crack animation](docs/img/mining.gif)

- Only affects deepslate. Cobbled deepslate, tiles, bricks and ores keep their speed.
- Drops and blast resistance do not change.
- No dependencies, not even Fabric API.

## Installation

| Minecraft | Java | Fabric Loader |
| --- | --- | --- |
| 1.21, 1.21.1 | 21 | any recent version |
| 26.2 | 25 | any recent version |
| 26.3 | 25 | 0.19.5 or newer |

Download the jar for your Minecraft version from [Releases](https://github.com/CodeW4VE/RipDeepslate/releases) or [Modrinth](https://modrinth.com/mod/ripdeepslate) and put it in `mods/`, on the server **and** on each client that wants the faster speed. A player without the mod mines deepslate at vanilla speed.

<!-- modrinth:end -->

## How it works

Deepslate has a hardness of 3.0, twice that of stone. The mod doubles the breaking speed of deepslate while a netherite pickaxe is in hand, which has the same effect as giving it the hardness of stone.

It has to run on both sides because the client predicts block breaking on its own. With the mod only on the server, the client would keep playing the slow animation and show ghost blocks.

## License

[MIT](LICENSE)
