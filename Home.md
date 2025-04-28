# Returner Configuration Guide

This page explains the available configuration options for Returners when using NeoForge, Forge, and Fabric.

## Global Settings

These settings apply to all Returners unless individually overridden.

| Setting         | Description                                                         | Range          | Default |
|-----------------|---------------------------------------------------------------------|----------------|---------|
| `duration_usage` | Time (in ticks) a player must hold right-click before teleportation. | 0 - 72000       | 60      |
| `cooldown`       | Time (in ticks) before the Returner can be used again.               | 0 - 72000       | 50      |
| `show_tooltip`   | Enables or disables tooltips globally.                              | true / false    | true    |

## Specific Returner Settings

Each Returner can override the global configuration:

### Magical Returner
| Setting         | Description                              | Value |
|-----------------|------------------------------------------|-------|
| `duration_usage` | Hold time override (-1 to use global).   | -1    |
| `cooldown`       | Cooldown override (-1 to use global).    | -1    |
| `show_tooltip`   | Show or hide tooltip.                   | true  |

### Hell's Returner
| Setting         | Description                              | Value |
|-----------------|------------------------------------------|-------|
| `duration_usage` | Hold time override (-1 to use global).   | 70    |
| `cooldown`       | Cooldown override (-1 to use global).    | 60    |
| `show_tooltip`   | Show or hide tooltip.                   | true  |

### Mysterious Returner
| Setting         | Description                              | Value |
|-----------------|------------------------------------------|-------|
| `duration_usage` | Hold time override (-1 to use global).   | 90    |
| `cooldown`       | Cooldown override (-1 to use global).    | 70    |
| `show_tooltip`   | Show or hide tooltip.                   | true  |

---

# Notes

- **Ticks**: 20 ticks = 1 second (Minecraft internal time).
- Setting a value to `-1` means it will **fall back to the global** setting.
- Tooltips can be disabled globally or individually per Returner.
