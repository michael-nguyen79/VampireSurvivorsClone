# VampireSurvivorsClone
<p align="center">
  <kbd>
    <img src="https://github.com/matthiasbroske/VampireSurvivorsClone/assets/82914350/03974781-70b2-45ed-bbd6-7148efcebbd7" alt="Demo"/>
  </kbd>
</p>

## About
A Vampire Survivors inspired mobile game built from scratch in Unity.

### Features
- 20+ upgradeable weapons and abilities
- 4 unique enemy types and 2 bosses
- Level up system
- Object pools for monsters, projectiles, items, chests, damage text, etc.
- Infinite background shader
- Mobile and PC input support
- Enemy spawn chance/rate keyframe system
- ScriptableObjects for straightforward character and level design
- English/简体中文/繁體中文 localization

## How to Play
1. Download this repository
2. Open in Unity 6000.6.11f1 (Unity 6.6)
3. Open `Assets/Scenes/Game/Main Menu.unity`
4. Press play

Choose **Start**, then **Select** on an owned character to enter `Level 1`.

### Unity 6.6 upgrade

The project uses Unity 6.6 packages, migrated sprite import settings, and the current
Rigidbody2D `linearVelocity` / `linearDamping` APIs. TextMesh Pro Essential
Resources are updated for uGUI 2.6 while preserving the project TMP Settings.
`com.unity.pipeline` enables local Unity CLI control of the Editor.

With the Editor open, check compilation and build a release with:

```bash
unity command console status --project-path .
unity command build run --target StandaloneOSX --output-path Builds/Release/macOS/VampireSurvivorsClone.app --options '["DetailedBuildReport"]' --confirm true --project-path .
unity command build status --project-path .
```

For WebGL, switch the active target first, then export the same two enabled scenes:

```bash
unity command build.target switch --target WebGL --confirm true --project-path .
unity command build.target switch_status --project-path .
unity command build run --target WebGL --output-path Builds/Release/WebGL --options '["DetailedBuildReport"]' --confirm true --project-path .
unity command build status --project-path .
```

Wait for each target switch and build to finish before continuing. Serve the WebGL
export over HTTP. Compressed `.gz` build files need `Content-Encoding: gzip` and
the MIME type of the uncompressed file; WebAssembly files use `application/wasm`.
Build output is ignored under `Builds/`.

Verified on 2026-12-01 with Unity 6000.6.11f1:

- Editor: main menu, character selection, Level 1, character movement, enemy spawning,
  and combat ran without new Console errors. After the TMP resource update, the final
  Editor Console had zero errors and no compilation failure.
- macOS arm64 Mono release: Development disabled, zero build errors, one warning
  about optional Apple App Info localization metadata. The player ran for 25 seconds
  without logged errors. Both the app and its extracted ZIP passed strict codesign
  verification; executable permissions were preserved.
- WebGL IL2CPP release: Development disabled, zero build errors and five compiler or
  toolchain warnings. The browser rendered the English menu, entered Level 1, accepted
  keyboard movement, rendered combat and XP drops, advanced the timer, and resumed
  gameplay after an ability upgrade. The browser Console had zero errors.

Reports, browser screenshots, checksums, and release ZIPs are stored locally under
`Builds/Release/`. Android, iOS, other desktop targets, and the Chinese locales were
not validated in this upgrade.


### Controls
- **Move**: Left Joystick/WASD/Arrow Keys
- **Use items**: Right DPad/ZXCV/1234

## Credit
### Art
- [Kenney](https://www.kenney.nl/assets)
- [Bonsaiheldin](https://opengameart.org/content/gold-treasure-icons-16x16)
### Fonts
- [Noto Sans CJK TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC/about)
