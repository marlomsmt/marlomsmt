# marlomsmt

**Software engineer · language runtimes, reverse engineering and systems tooling**

I rebuild undocumented systems from their binaries and data, mostly around Bungie's **Tiger engine**: getting its proprietary scripting language, BungieScript, to run outside its original environment, and building the servers, tooling and client extensions around it. I work in Rust, C++, C#, Python and JavaScript, on Linux, and I run long projects through AI coding agents with strict evidence and verification rules.

Code repositories are private; access on request.


---

## At a glance

| | |
|---|---|
| **Focus** | Language runtimes and VMs, reverse engineering, client/server protocols, engine tooling |
| **Languages** | Rust · C · C++20 · C# / .NET 9 · Python · JavaScript (Node.js) · BungieScript / EncounterScript · QML · HLSL · Lua · Bash |
| **Reverse engineering** | x86-64 disassembly · GDB live-memory tracing · bytecode and network-protocol decoding · RTTI / schema recovery · binary formats |
| **Platform** | Linux (Arch, Hyprland) · Wine/Proton · cross-compiling Windows code on Linux (clang-cl, lld-link, xwin) · Git |
| **AI tooling** | Claude Code agent workflows · custom agent skills · context and handoff design · evidence-gated review |
| **Learning** | Unreal Engine 5 (Epic Games courses) · Rust, C and Python in depth |

---

## 1. BungieScript runtime and mission-script engineering

*Tiger engine, PS4 build 56578 · Rust · Node.js · Python · 2026*

BungieScript is Bungie's proprietary, Python-derived scripting language. In the Tiger engine it never runs on the game client: it runs on an **activity host server** that receives "incidents" from clients (kills, pickups, triggers) and sends back the data that drives the world (spawns, objectives, phases). With the original servers gone, the scripts have nowhere to run.

I extended a community preservation server so these scripts run again:

```mermaid
flowchart LR
    C["Game client<br/>(PS4 build in a shadPS4 emulator fork)"] -- "incidents · object-state frames" --> H["Rust activity host<br/>(protocol, memberships, profile store)"]
    H -- "world rows · objectives · spawns" --> C
    H <-- "JSON lines, 10 Hz ticks,<br/>deterministic replay" --> S["Node.js script sidecar"]
    S --> V["BullShcript compiler + VM<br/>(open-source BungieScript reimplementation)"]
    V --> E["EncounterScript missions<br/>.es / .esp"]
    T["Offline coverage harness"] -. "drives the same sidecar<br/>without a game client" .-> S
```

**What I built and fixed**

- **Script runtime integration.** Scripts compile and run on [BullShcript](https://github.com/Blam-Network/tiger/tree/main/packages/bullshcript), an open-source compiler and VM for BungieScript, inside a Node.js sidecar. The sidecar speaks a versioned JSON-lines protocol with the Rust host: the host owns the clock (10 Hz ticks matching the client's sensor stamp), messages are handled strictly in order, and the same input stream always produces the same output, so any live run can be replayed offline.
- **Native bindings.** Wired client events through the server into the VM's natives: pickups into loot objectives, object destruction and named-member deaths into kill objectives, actor binding, and command-script acknowledgements for scripted dropship flights. Each one unblocked a class of objective that never completed before.
- **Writing in the language.** Authored EncounterScript missions and phases (`.es` / `.esp`) from the game's content data. Two missions had no surviving script in any known build and were written from scratch from the content alone.
- **Toolchain.** A generator that writes encounter scripts for unscripted missions; an identifier-binding checker that validates every script identifier against content; and an offline coverage harness that compiles and runs every activity's scripts, modelling drops, interactables and dropships. **22 story missions** now run start to finish offline, including the final mission and expansion content.
- **Rust server.** Fixed protocol bugs in per-family profile versioning and delta pushes that kicked or crashed clients; decoded the client's object-state ("sense") frames, including new component types, so scripts see the world; made progression, XP and quest objectives reach the client.
- **Engine reverse engineering.** Traced the client's unlock system through its requirement bytecode and live memory to open all content on an end-game character; mapped the Director (map screen) gating flags.

**Scale:** 184 commits, ~66,000 lines added across server, tools and notes (Nov 2026), plus a 39-commit emulator fork.

---

## 2. GPU emulation fixes for the Tiger engine renderer

*shadPS4 emulator fork and native client port · C++ · Vulkan · 2026*

Rendering bugs in an emulated console game are data problems: the right answer is in the GPU's memory, the question is which copy the emulator served. I fixed them by tracing real frame data rather than guessing.

- **Water depth.** Water read a stale depth copy: a never-written alias image at the same address, and a resized copy refreshed once per GPU submit instead of per frame. Fixed with write-sequence tracking on render targets and alias retirement in the texture cache.
- **Lamp and bloom flicker.** Reverse-engineered the engine's visibility manager (per-object occlusion queries with randomised re-query countdowns) and emulated GPU-side predication (`SET_PREDICATION`) correctly.
- **Lights, auto-exposure, shadows.** Masked stencil clears that wiped other stencil bits (all local lights missing); a CPU-read luminance row never written back (auto-exposure stuck); a sun-shadow cache that skipped **31.5 million** redundant caster draws with no visual change.
- **A GPU hang** (NVIDIA Xid 69) traced to an undefined vertex format and fixed in the renderer.
- **Performance.** Draw-path work (texture-binding memo, buffer-promotion, per-thread stats), an in-game performance panel (fps, 1% / 0.1% lows, frame-time graph), a FOV hook and PC mouse/keyboard controls.

---

## 3. Tiger engine client mod loader and content editor

*PC build 86657 · C++ · C# / .NET 9 · D3D11 · Jun 2026 to present*

```mermaid
flowchart LR
    ST["Sugar Studio<br/>(.NET 9 / D3D11 editor, runs under Proton)"] -- "Build and install:<br/>packages, patches, mod.json" --> M["mods/ folder"]
    K["Package-key export<br/>(client.dump_package_keys)"] --> ST
    M --> L["Ported mod loader in the client DLL:<br/>package overlay, table merge, config bake"]
    L --> G["Game client"]
    L --> P["In-game Mods page, mod config,<br/>performance overlay"]
```

- **Mod loader port.** Hand-ported a ~13,000-line mod loader from one open-source client (Sunrise) into another (Dawn). The two codebases share no git history and only 6 of ~1,000 common-path files were identical, so this was a manual re-implementation against a different architecture, not a merge.
- **Package-key export** so an external editor can build content packages the client accepts.
- **Sugar Studio.** A fork of Sunrise Studio, a .NET 9 / Dear ImGui / D3D11 content editor. Cross-built on Linux (`dotnet` + Windows targeting) and run under Proton; added a headless mode that renders the UI and saves screenshots for automated checks, and headless world / props / materials commands. Indexes about 2.9 million game assets.
- **Client features.** A performance-overlay mod (drawn by the DLL, configured from mod data) and in-game mod configuration; a live link between editor and running client.

---

## 4. Caelestia desktop shell

*QML / Quickshell · Wayland (Hyprland) · 2026*

[Caelestia](https://github.com/caelestia-dots/shell) is a Quickshell desktop shell whose whole layout model assumes a bar on the left edge. I re-architected it:

- **Bar moved to the top.** Every place the shell used the bar's width as a left inset now uses its height as a top inset: exclusion zones, panel offsets, popout anchoring and input hit regions. Workspaces render through a rotated container so the existing vertical component works horizontally.
- **Launcher on the left edge**, vertically centred; **dashboard at the bottom centre** with its tab strip flipped.
- **Update center (new module):** a hover drawer backed by a service that polls pacman and AUR updates and the Arch Linux news feed, with one-click "update all".
- 27 files, about 750 lines changed against upstream v2.5.0.

---

## 5. Hearthlight

*C++20 · Direct3D 11 · Bethesda Creation Engine · 2026*

A from-scratch renderer plugin that replaces the engine's lighting with a physically based, light-source-driven model.

- **Runtime shader engine:** compiles and hot-swaps the engine's lighting shaders, with an on-disk bytecode cache.
- **Lighting:** linear-space, inverse-square point lights, clustered so many lights stay cheap.
- **Post-processing:** auto-exposure, filmic tonemapping and aerial-perspective fog, tuned against reference footage.
- **DLSS / DLAA** through NVIDIA Streamline; in-game Dear ImGui menu with live sliders.
- Cross-compiled on Linux with clang-cl, lld-link and the xwin Windows SDK. About 3,200 lines.

---

## How I work with AI

I direct AI coding agents (Claude Code) like a team lead: clear goals, the right context, and proof before anything ships. Everything above was built this way.

- **Context engineering.** Custom agent skills (reusable instruction packs) for each domain: mission scripting, game launch and logging, binary reverse engineering, desktop shell, mod tooling. New sessions start with the right knowledge instead of rediscovering it.
- **Continuity.** Handoff files and a verified-findings log keep multi-week work consistent across sessions, context resets and accounts.
- **Quality.** Evidence-first rules: no fix without disassembly, live memory or script proof; every change verified in the running system; confident-but-wrong output gets caught and reverted.
- **Efficiency.** Offline harnesses instead of hour-long live runs; one focused agent instead of a parallel swarm, after measuring that unchecked fan-out burned 30% of a usage budget in two minutes.
- **Judgement.** Agents run long debugging and packaging work unattended; licensing, publishing and design calls stay with me.

---

## Acknowledgements

This work builds on community projects: the d1reimagined server and emulator fork, AKnumbers' native client port, Blam Network's BullShcript, the Dawn and Sunrise clients and Sunrise Studio, shadPS4, Caelestia and Community Shaders. Credit for the foundations is theirs.
