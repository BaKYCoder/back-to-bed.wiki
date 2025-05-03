# ⚙️ Configuration Guide — Version 1.2.0

This page explains how to configure the behavior of Returner items in **Back To Bed** using the built-in config systems.

> 🛠️ Configuration is supported on **Fabric**, **Forge**, and **NeoForge**.  
> Fabric requires [MidnightLib](https://modrinth.com/mod/midnightlib) v1.5.6 or newer.

---

## 🗂️ Config File Locations

| Loader     | Path                          | Format |
|------------|-------------------------------|--------|
| Forge      | `config/backtobed-common.toml` | TOML   |
| NeoForge   | `config/backtobed-common.toml` | TOML   |
| Fabric     | `config/backtobed.json`        | JSON   |

---

## 🧰 Global vs. Per-Returner Settings

- **`global`**: Settings that apply to *all* returners unless individually overridden.
- **Returner-specific sections**: Allow customizing each Returner's cooldown, charge time, and tooltip visibility.

---

## Forge / NeoForge Example (`backtobed-common.toml`)

```toml
# Global configuration for all returners.
# Individual returners can override these settings.
[global]
	# Time (in ticks) a player must wait before teleportation occurs.
	# Range: 0 ~ 72000
	duration_usage = 60

	# Time (in ticks) before the returner can be used again after teleportation.
	# Range: 0 ~ 72000
	cooldown = 50

	# Set to false to disable tooltips for all returners, regardless of individual settings.
	show_tooltip = true

# Specific configuration for 'magical_returner'.
[magical_returner]
	duration_usage = -1   # Use global value
	cooldown = -1         # Use global value
	show_tooltip = true

# Specific configuration for 'hells_returner'.
[hells_returner]
	duration_usage = 70
	cooldown = 60
	show_tooltip = true

# Specific configuration for 'mysterious_returner'.
[mysterious_returner]
	duration_usage = 90
	cooldown = 70
	show_tooltip = true

# Specific configuration for 'tresrealm_returner'.
[tresrealm_returner]
	duration_usage = 75
	cooldown = 95
	show_tooltip = true

```

## Fabric Example (`backtobed.json`)

```json
{
  "global": {
    "duration_usage": 60,
    "cooldown": 50,
    "show_tooltip": true
  },
  "returners": {
    "magical_returner": {
      "duration_usage": -1,
      "cooldown": -1,
      "show_tooltip": true
    },
    "hells_returner": {
      "duration_usage": 70,
      "cooldown": 60,
      "show_tooltip": true
    },
    "mysterious_returner": {
      "duration_usage": 90,
      "cooldown": 70,
      "show_tooltip": true
    },
    "tresrealm_returner": {
      "duration_usage": 75,
      "cooldown": 95,
      "show_tooltip": true
    }
  }
}
```

## 📝 Notes

- `duration_usage`: Charge time before teleportation activates (in ticks; 20 ticks = 1 second).

- `cooldown`: Time after teleport before the item can be reused.

- `show_tooltip`: Whether to display tooltip info in the item description.

- Use `-1` to inherit the global value for a specific Returner.


## 🔗 Related Pages

- 📄 [Version 1.2.0 Overview](Overview.md)
- 🔮 [Returner Items](Returners.md)