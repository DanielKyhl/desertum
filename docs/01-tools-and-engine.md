# 01 — Tools & Engine

*Researched 13 Dec 2026. Versions and prices change, so recheck before buying anything.*

## TL;DR — what to download

| Job | Tool | Cost | Why |
|---|---|---|---|
| **Engine** | **Godot 4.8** (Standard build, *not* .NET), using **GDScript** and the **Compatibility** renderer | Free (MIT) | Small, fast and good at 2D. It runs on weak PCs, exports to Windows, Mac, Linux, web and mobile, and everything is saved as plain text that Claude can read and write directly. |
| **Main art** | **Affinity** (the combined app) | Free since Oct 2025 | Vector-style cartoon art, which matches the look Kingdom Rush got from Flash/Animate. |
| **Painted art** | **Krita 5.3** | Free | Backgrounds, terrain and textures, plus painting over Blender renders. |
| **3D helper (optional)** | **Blender 5.3** | Free | Block out towers and buildings so angles and upgrade tiers stay consistent, render them, then paint over. Don't ship raw 3D renders. |
| **Animation** | Godot's built-in **Skeleton2D + AnimationPlayer** (cut-out animation) plus flipbook sprite FX | Free | No extra tool to learn. Spine ($69–$379) only if the built-in tools fall short later. |
| **VFX** | Godot **CPUParticles2D** + hand-drawn effect sprites | Free | CPU particles are the safer choice on low-end PCs. |
| **Audio editing** | **Audacity 4** (REAPER $60 if you start composing) | Free | Cutting, levelling and layering SFX. |
| **Sounds/music** | Kenney audio (CC0), Sonniss GDC bundle (free), Incompetech (CC-BY, credit needed), Freesound (check each file's licence) | Free | Good enough to ship, not just placeholders. |
| **Version control** | **Git + GitHub** (private repo) + **Git LFS** for `.kra .psd .afdesign .blend .wav` | Free | Undo button for the whole project. Claude Code can run Git for you. |

## Why Godot over the alternatives

- **Unity 6.7 LTS:** the biggest ecosystem, and the runtime fee is gone. But the editor and builds are much heavier, and its scene/prefab files are full of GUID references that break when edited by hand, which makes AI-assisted work harder.
- **GameMaker:** excellent for 2D, and from 1 Jan 2027 its new runtime is free for commercial PC releases. Its project files are awkward to edit outside the editor, though.
- **Defold:** the smallest runtime of the lot, with Lua and text files. But the community is small and there are almost no tower defense tutorials.
- **Unreal 5.8:** a 3D-first engine whose 2D tools no longer get new features. Overkill for this.
- **Godot advantages for this project:** `.tscn` scene files and `.gd` scripts are readable text, so Claude can build scenes, towers, enemies and UI directly. Starter projects exist too, e.g. *Tower Defense Core Lite* (MIT) in the asset library and the Quiver tower defense tutorial on GitHub.

## What Kingdom Rush itself uses (so we copy the *approach*, not the game)

- **Art:** 2D cartoon art drawn in Flash/Adobe Animate, finished in Photoshop. It is **not** 3D. That's why it looks rich but runs on anything.
- **Engine:** the original was Flash. Later releases run on an in-house, Lua-based engine (SteamDB detects LÖVE/Love2D for the Steam versions; Vengeance used Cocos2d-x).
- **What that means for us:** 2D art in a light engine. Godot + Affinity/Krita is the free, modern version of that setup.

## The real bottleneck: art

Code is the easy part with Claude's help. Getting art that is **consistent** across hundreds of sprites is the hard part. Options, roughly from most to least control:

1. **Draw it yourself in a simple, bold style.** Thick outlines, flat colours and one shading layer are learnable in Affinity, and Kingdom Rush's style is forgiving.
2. **Blender block-out → paint-over.** Model simple tower shapes once, render every upgrade tier from the same camera, then paint over them in Krita. This gives you consistency for free.
3. **Asset packs as a base**, e.g. Kenney (CC0, has tower defense packs) or CraftPix (commercial use OK, fantasy tower defense packs). Unify them with a shared palette and outline pass.
4. **Commission an artist** for the hero, key enemies and the store capsule art.
5. **AI-generated art.** The weak points are keeping one style across a whole game and producing animation frames. Steam (rules revised Jan 2026) requires you to disclose AI content that players see or hear, and purely AI-made art can't be copyrighted in the US. Usable for concepts and placeholders, risky as final art.

## Recommended project settings (when we start)

- Godot 4.8, **Compatibility** renderer, 1920×1080 base resolution, stretch mode `canvas_items`, aspect `expand`
- GDScript only (C# projects can't export to web)
- Create the Git repo with Godot's generated `.gitignore`/`.gitattributes`, ignore `.godot/`, and keep raw art sources in `/art_src` tracked with LFS
