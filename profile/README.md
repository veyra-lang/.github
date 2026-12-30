<p><a href="https://veyra-lang.github.io/veyra/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/header-dark.webp">
<img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/header-light.webp" alt="Veyra. A fast language for games and live simulations. The letters are 131,072 grains moved by one kernel fn." width="100%">
</picture>
</a></p>

**Write a rule once. Run it in a browser, in a native app and on a GPU.** Veyra comes with a compiler written in itself, a 2D and 3D engine and an editor that opens in a browser tab.

[**Try it in the browser**](https://veyra-lang.github.io/veyra/lab/) · [Get the compiler](https://github.com/veyra-lang/veyra/releases/latest) · [Make a game](https://veyra-lang.github.io/engine/studio/start.html) · [Read the guide](https://github.com/veyra-lang/veyra/blob/main/docs/language.md) · [See the benchmarks](https://veyra-lang.github.io/veyra/benchmarks/)

## One rule, three targets

```rust
field crate[100_000] { y: real, speed: real }

pub kernel fn fall(dt: real) {
    each c in crate {
        c.speed -= 9.8 * dt
        c.y += c.speed * dt
    }
}

pub fn main() -> real {
    for step in 0..60 { fall(16ms) }
    return crate[0].y
}
```

A `field` keeps each column together in memory. A `kernel fn` updates every row, and the compiler checks that no two rows write to the same cell. Save the program as `crates.vey` and pick a target.

| Command | What you get |
| --- | --- |
| `veyra build crates.vey -o crates.wasm` | A WebAssembly module of less than 500 bytes, with SIMD |
| `veyra build crates.vey --native -o crates` | A native program. Add `--threads 4` to share the rows between cores |
| `veyra inspect crates.vey` | The WebGPU shader for `fall` and a description of its data |

## What you can count on

- **The same inputs give the same run.** Record a game, change a rule and see the first moment where the two runs differ.
- **Mistakes stop early.** An angle where a time belongs, a wrong type or two rows that write to one cell are compiler errors with a line and a reason.
- **Small downloads.** There is no runtime and no garbage collector to ship.
- **Room for a coding agent.** `veyra focus` hands over one function instead of the whole project. `veyra patch` checks the edit before it is saved.

## Make a game

<a href="https://veyra-lang.github.io/engine/studio/start.html"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/editor.webp" alt="Veyra Studio with a small 3D island game, its scene tree, a timeline and the settings of the player" width="100%"></a>

[**Veyra Studio**](https://veyra-lang.github.io/engine/studio/start.html) runs in a browser tab. Place objects, change a rule, press Play and rewind to any tick. [Follow the first game guide](https://veyra-lang.github.io/engine/guide/) or [let an agent test your level](https://veyra-lang.github.io/engine/guide/agents.html).

## Play what is already made

<a href="https://veyra-lang.github.io/engine/wheel/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/wheel.webp" alt="Mimo &amp; the Moonwheel" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/rover/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/rover.webp" alt="Rover Rally" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/arcade/?map=4&amp;mode=7&amp;play=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/arcade.webp" alt="Fizz Riot" width="32%"></a>
<a href="https://leonida-drive.io/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/leonida-drive.webp" alt="Leonida Drive" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/islands/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/islands.webp" alt="Skyloam" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/powder/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/powder.webp" alt="Last Light" width="32%"></a>
<a href="https://veyra-lang.github.io/engine/character/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/character.webp" alt="Kite Post" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/play/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/play.webp" alt="Skyline Rush" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/frost/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/frost.webp" alt="Winter Post" width="32%"></a>

Look inside: [how Rover Rally works](https://veyra-lang.github.io/veyra/guide/rover.html) · [Leonida Drive, code and measurements](https://veyra-lang.github.io/veyra/leonida/) · [Fizz Riot campaign](https://veyra-lang.github.io/veyra/arcade/?campaign=1)

<details>
<summary><b>11 more games</b></summary>
<br>

<a href="https://veyra-lang.github.io/veyra/d/chess/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/chess.webp" alt="Chess" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/maze/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/maze.webp" alt="Backstage" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/echo/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/echo.webp" alt="Second Take" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/bridge/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/bridge.webp" alt="Paper Bridge" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/rail/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/rail.webp" alt="Last Train Home" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/runes/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/runes.webp" alt="Runeweaver" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/deep/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/deep.webp" alt="Below the Blue" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/silk/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/silk.webp" alt="Red Thread" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/glass/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/glass.webp" alt="Prism Abbey" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/cards/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/cards.webp" alt="Borrowed Crown" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/radio/?campaign=1"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/radio.webp" alt="Dead Air" width="32%"></a>

</details>

<details>
<summary><b>14 projects in graphics, science and learning</b></summary>
<br>

<a href="https://veyra-lang.github.io/engine/island/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/island.webp" alt="Cala Luma" width="32%"></a>
<a href="https://veyra-lang.github.io/engine/murmuration/?birds=8192"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/murmuration.webp" alt="Murmuration" width="32%"></a>
<a href="https://veyra-lang.github.io/engine/lighting/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/lighting.webp" alt="The Sun Room" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/islet/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/islet.webp" alt="Headlands" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/wind/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/wind.webp" alt="Wind Works" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/orbit/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/orbit.webp" alt="Tidal Arms" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/coral/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/coral.webp" alt="Coral Atlas" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/bulb/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/bulb.webp" alt="The Eighth Fold" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/parallax/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/parallax.webp" alt="Depth Studio" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/draw/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/draw.webp" alt="Shape School" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/voice/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/voice.webp" alt="Silent Words" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/verse/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/verse.webp" alt="Verse Lab" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/attention/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/attention.webp" alt="Attention Atlas" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/loom/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/loom.webp" alt="Handloom" width="32%"></a>

</details>

<details>
<summary><b>12 editors, data and network tools</b></summary>
<br>

<a href="https://veyra-lang.github.io/engine/studio/start.html"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/studio.webp" alt="Veyra Studio" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/builder/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/builder.webp" alt="Veyra Build" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/ledger/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/ledger.webp" alt="Ledger · Local LLM" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/meet/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/meet.webp" alt="Veyra Rooms" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/link/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/link.webp" alt="Wire room" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/loop/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/loop.webp" alt="Pocket Circuit" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/rows/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/rows.webp" alt="Million Rows" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/ink/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/ink.webp" alt="Ink Engine" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/routes/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/routes.webp" alt="Last Mile" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/sound/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/sound.webp" alt="Deep Frequency" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/rpc/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/rpc.webp" alt="Signal Lab" width="32%"></a>
<a href="https://veyra-lang.github.io/veyra/d/stack/"><img src="https://cdn.jsdelivr.net/gh/veyra-lang/.github@7a4bb1090646ec7087e6bcd2b9ffcb3fb7d517ce/profile/art/stack.webp" alt="Night Stack" width="32%"></a>

</details>

## Find your way

| Repository | What is inside | Start with |
| --- | --- | --- |
| [**veyra**](https://github.com/veyra-lang/veyra) | The language, its compiler and the native runtime | [Build it and run a program](https://github.com/veyra-lang/veyra#try-it) |
| [**engine**](https://github.com/veyra-lang/engine) | The 2D and 3D engine, Studio, replays and exports | [Change a rule in a game](https://veyra-lang.github.io/engine/guide/) |
| [**labs**](https://github.com/veyra-lang/labs) | The playground, the demos, integrations and benchmarks | [Repeat the measurements](https://github.com/veyra-lang/labs/tree/main/bench) |

Veyra is a preview. It has no heap yet and few libraries, and the syntax can still change. Bug reports and pull requests are welcome in [veyra](https://github.com/veyra-lang/veyra/blob/main/CONTRIBUTING.md), [engine](https://github.com/veyra-lang/engine/blob/main/CONTRIBUTING.md) and [labs](https://github.com/veyra-lang/labs/blob/main/CONTRIBUTING.md). The source is available under [MITNC-1.0](https://github.com/veyra-lang/veyra/blob/main/LICENSE).
