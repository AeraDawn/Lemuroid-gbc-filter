# Lemuroid: Game Boy Color LCD filter

This fork adds a **Game Boy Color LCD** display filter to Lemuroid. It does three things:

- **Accurate colors.** It applies Pokefan531's measured GBC color matrix in linear light, at 94% brightness. The real GBC panel is dimmer and less saturated than a phone screen.
- **Dot-matrix screen.** It draws the gaps between pixels and faint vertical RGB subpixel stripes. Both are antialiased. Both fade out on their own if the screen is too small to draw them cleanly.
- **LCD ghosting.** It keeps a buffer of past frames at native 160x144 and updates it once per emulated frame. Pixels change at different speeds going lighter and going darker, so moving objects leave a short trail. Games that rely on flicker for transparency look right too. Because it's tied to emulated frames, it behaves the same on 60, 90 and 120 Hz displays.

When the filter is active, Gambatte's own color correction and frame mixing are forced off, so nothing gets applied twice.

![Preview: plain image on the left, GBC LCD filter on the right](docs/gbc-lcd-preview.png)

## Download

GitHub Actions builds the APK on every push to `master`. Get it from the **latest** release on the Releases page, or from the artifacts of the newest run on the Actions tab.

## Build locally

You need Android Studio, or the Android SDK plus NDK and CMake 3.22.1.

```bash
mkdir lemuroid-gbc && cd lemuroid-gbc

# Library: the patch is based on tag 0.14.0, which is the version Lemuroid uses
git clone https://github.com/Swordfish90/LibretroDroid.git
cd LibretroDroid
git checkout 0.14.0 && git switch -c gbc-lcd
git submodule update --init --recursive
git am ../Lemuroid/patches/libretrodroid-gbc-lcd.patch
# Lemuroid resolves AGP 8.7.1, so the included build has to use the same version
sed -i "s/com.android.tools.build:gradle:[0-9.]*/com.android.tools.build:gradle:8.7.1/" build.gradle
cd ..

# App: the patch is based on commit 3625bc1
git clone https://github.com/Swordfish90/Lemuroid.git
cd Lemuroid
git checkout 3625bc121d5d79fd4b80ce930fb0f3236c9334e8 && git switch -c gbc-lcd
git submodule update --init --recursive
git am ../lemuroid-gbc-lcd.patch

./gradlew assembleFreeDynamicDebug   # or open the Lemuroid folder in Android Studio
```

`LibretroDroid` and `Lemuroid` must be sibling folders. Lemuroid's `settings.gradle.kts` uses `includeBuild("../LibretroDroid")` to build against the patched library instead of the JitPack artifact.

The build variant names can change between Lemuroid versions. Run `./gradlew tasks` to see the current `assemble*` tasks. The "free dynamic" variant downloads cores the first time you open a system; use `assembleFreeBundleDebug` to build them into the APK instead.

## Use

Go to Settings → Display filter and pick **Game Boy Color LCD**. On **Auto**, GBC games use it automatically. HD mode overrides the filter, so leave HD mode off.

## Tuning

All the settings live in `ShaderConfig.GBCLCD(...)` in LibretroDroid. Lemuroid creates the filter in `ShaderChooser.kt`.

| Parameter | Default | What it does |
|---|---|---|
| `colorCorrection` | 1.0 | 0 = raw colors, 1 = GBC-accurate colors |
| `luminance` | 0.94 | Overall panel brightness |
| `gridStrength` | 1.0 | How visible the dot matrix is |
| `gridGap` | 0.14 | Width of the gap between pixels, as a fraction of pixel spacing |
| `gapBrightness` | 0.45 | Brightness of the gaps compared with the pixel |
| `subpixels` | 0.20 | How visible the RGB stripes are (shown at about 6x scale and above) |
| `ghosting` | 1.0 | 0 = off, 1 = calibrated response |
| `responseRise` / `responseFall` | 0.42 / 0.55 | How much of a lighter or darker change finishes each frame. Lower means longer trails. |

Example: `ShaderConfig.GBCLCD(subpixels = 0f, ghosting = 0.7f)`
