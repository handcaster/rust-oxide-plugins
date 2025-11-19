A collection of custom plugins for Rust servers running the Oxide/uMod framework. These plugins enhance gameplay and server administration with unique weapons and helpful UI tools.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-Server-orange.svg)](https://rust.facepunch.com/)
[![Oxide](https://img.shields.io/badge/Framework-Oxide%2FuMod-blue.svg)](https://umod.org/)

---

## 📦 Plugins

### 🔨 Build UI (Build.cs)
**Version:** 1.1.0

A comprehensive building and gear management UI for server administrators and authorized players.

#### Features
- **Three organized tabs:**
  - 🏗️ **Building** - Construction materials, tools, and utilities
  - 🎨 **Decorations** - Furniture and decorative items
  - ⚔️ **Gear** - Weapons, armor, ammo, and attachments (4 pages)
- **ESC key support** - Close UI naturally
- **Clean, intuitive interface** with item icons
- **Permission-based access**
- **Instant item giving** - UI stays open while spawning items

#### Commands
```
/build or /b - Open the Build UI
```

#### Permissions
```
build.use - Access to the Build UI
```

#### Configuration
Fully customizable items, skins, and quantities can be modified in the code.

---

### 🚁 Patrol Helicopter Rotor Health (PHRH.cs)
**Version:** 1.0.0

Displays real-time health bars for patrol helicopter rotors when targeting them.

#### Features
- **Main & tail rotor health tracking**
- **Color-coded health bars** (green/yellow based on damage)
- **Auto-show/hide** - Appears when targeting, disappears after 1 second
- **Non-intrusive HUD** positioned above hotbar
- **Real-time updates** (100ms refresh rate)

#### No Commands Required
Automatically works when players look at patrol helicopters.

---

### 💀 Mini Death (MiniDeath.cs)
**Version:** 1.0.0

Transforms the Minigun into a devastating rocket launcher that fires high-velocity rockets.

#### Features
- **300-round capacity** of HV rockets
- **Full auto rocket spam** - Fires HV rockets at minigun fire rate
- **8x damage multiplier** - Octuple explosion damage
- **Custom ammo system** - Uses HV rockets instead of 5.56
- **Reload animations** - Smooth reload mechanics
- **Skin support** - Apply custom skins with `/mdskin`

#### Commands
```
/givemd - Spawn a Mini Death
/mdskin <skinid> - Apply skin to Mini Death in hand
```

#### Permissions
```
minideath.give - Spawn and customize Mini Death
```

#### Configuration
```json
{
  "MiniDeathSkinId": "0",
  "MiniDeathDisplayName": "Mini Death",
  "MaxAmmoCapacity": 300,
  "AmmoType": "ammo.rocket.hv",
  "ProjectileSpeed": 300.0,
  "DamageMultiplier": 8.0
}
```

---

### 🔫 Hand Cannon (HandCannon.cs)
**Version:** 1.0.0

Converts a Python revolver into a handheld rocket launcher with style.

#### Features
- **6-round capacity** of HV rockets
- **Portable devastation** - Python firing rockets
- **Custom reload system** - Uses HV rockets as ammo
- **Smooth animations** - Maintains revolver reload feel
- **Skin support** - Apply custom skins with `/hcskin`

#### Commands
```
/givehc - Spawn a Hand Cannon (includes 30 HV rockets)
/hcskin <skinid> - Apply skin to Hand Cannon in hand
```

#### Permissions
```
handcannon.give - Spawn and customize Hand Cannon
```

#### Configuration
```json
{
  "HandCannonSkinId": "0",
  "HandCannonDisplayName": "Hand Cannon",
  "MaxAmmoCapacity": 6,
  "AmmoType": "ammo.rocket.hv",
  "ProjectileSpeed": 200.0
}
```

---

## 🚀 Installation

1. **Download** the plugin files from this repository
2. **Place** the `.cs` files in your server's `oxide/plugins/` directory
3. **Restart** your server or use `oxide.reload <PluginName>` in console
4. **Configure** permissions and settings as needed

---

## ⚙️ Requirements

- **Rust Dedicated Server**
- **Oxide/uMod Framework** (latest version recommended)
- **Server admin access** for permission management

---

## 🔐 Permissions Setup

Grant permissions using Oxide commands:

```bash
# Grant to a player
oxide.grant user <name|steamid> <permission>

# Grant to a group
oxide.grant group <group> <permission>

# Example: Give admin access to all plugins
oxide.grant user handcaster build.use
oxide.grant user handcaster minideath.give
oxide.grant user handcaster handcannon.give
```

---

## 🎯 Usage Examples

### Building and Gearing Up
```bash
/build                    # Open UI
[Click tabs to navigate]
[Click items to spawn]
[Press ESC to close]
```

### Creating Custom Weapons
```bash
/givehc                   # Get Hand Cannon
/hcskin 123456789        # Apply custom skin
[Load with HV rockets]
[Reload with R key]

/givemd                   # Get Mini Death
/mdskin 987654321        # Apply custom skin
[Spray 300 rockets]
```

---

## 🛠️ Configuration

Each plugin generates a config file in `oxide/config/`:
- `Build.json` - UI layout and items
- `MiniDeath.json` - Weapon stats and behavior
- `HandCannon.json` - Weapon stats and behavior

Edit these files and reload the plugin to apply changes.

---

## 🐛 Known Issues

- **MiniDeath/HandCannon**: Ammo type shows as rifle/pistol ammo in UI but functions as rockets
- **Build UI**: Some item skins may not load if external image hosts are down
- **PHRH**: Requires line of sight to helicopter to display health

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👤 Author

**handcaster**
- GitHub: [@handcaster](https://github.com/handcaster)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ⭐ Support

If you find these plugins useful, consider:
- ⭐ Starring this repository
- 🐛 Reporting bugs via Issues
- 💡 Suggesting new features
- 🔧 Contributing improvements

---

## 📸 Screenshots

*Coming soon - Add screenshots of your plugins in action!*

---

## 🔄 Changelog

### Build v1.1.0
- Added ESC key support
- Improved UI responsiveness
- Added gear pagination (4 pages)

### MiniDeath v1.0.0
- Initial release
- 300-round rocket capacity
- 8x damage multiplier

### HandCannon v1.0.0
- Initial release
- 6-round rocket capacity
- Portable rocket launcher

### PHRH v1.0.0
- Initial release
- Real-time rotor health tracking

---

<div align="center">

**Made with ❤️ for the Rust community**

[Report Bug](https://github.com/handcaster/rust-oxide-plugins/issues) · [Request Feature](https://github.com/handcaster/rust-oxide-plugins/issues)

</div>
