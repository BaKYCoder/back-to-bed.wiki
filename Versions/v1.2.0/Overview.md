# 📄 Back To Bed — Version 1.2.0

**Release Date:** 03.05.2025  
**Minecraft Compatibility:** 1.21 - 1.21.1  
**Loaders Supported:** Fabric, Forge, NeoForge

---

## 🆕 New Features

<p style="display: flex; align-items: center; gap: 8px;">
  <img src="https://raw.githubusercontent.com/BaKYCoder/back-to-bed/refs/heads/assets/icons/hells_returner_64.png" style="image-rendering: pixelated;" width="32" height="32" />
  <strong>Hell's Returner</strong> – Teleports you back from the <strong>Nether</strong>.
</p>

<p style="display: flex; align-items: center; gap: 8px;">
  <img src="https://raw.githubusercontent.com/BaKYCoder/back-to-bed/refs/heads/assets/icons/mysterious_returner_64.png" style="image-rendering: pixelated;" width="32" height="32" />
  <strong>Mysterious Returner</strong> – Teleports you back from the <strong>End</strong>.
</p>

<p style="display: flex; align-items: center; gap: 8px;">
  <img src="https://raw.githubusercontent.com/BaKYCoder/back-to-bed/refs/heads/assets/icons/tresrealm_returner_64.png" style="image-rendering: pixelated;" width="32" height="32" />
  <strong>Tresrealm Returner</strong> – Works across <strong>all vanilla dimensions</strong>.
</p>

> All new Returners behave like the Magical Returner but with dimension-specific restrictions and configurable charge times and cooldowns.

---

## ✨ Improvements

- 🛠️ Tooltips now clearly show:
    - Charge duration
    - Cooldown time
    - Target dimension for teleportation

---

## ⚙️ Technical Changes

- ✅ Added support for config files:
    - **Forge / NeoForge**: `config/backtobed-common.toml`
    - **Fabric**: `config/backtobed.json` (requires [MidnightLib](https://modrinth.com/mod/midnightlib) v1.5.6+)
- Configurable settings include:
    - Charge time
    - Cooldown
    - Tooltip visibility

📖 See the [Configuration Guide](Configuration.md) for setup help and examples.

---

## 🐛 Bug Fixes

- ✅ Fixed: **Magical Returner** no longer hides dimension restrictions in tooltips.
- ✅ Fixed: Cooldown no longer applies if teleportation fails.
- ✅ Fixed: Teleportation particles now appear at the correct position.
- ✅ Fixed: Custom item name color persists after renaming in an anvil.

---

## 🔗 Related Pages

- 🔮 [Returner Items](Returners.md)
- ⚙️ [Configuration Guide](Configuration.md)

---

## 📜 License

Released under the [MIT License](https://opensource.org/license/mit/).
