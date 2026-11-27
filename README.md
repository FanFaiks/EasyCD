<img width="400" height="400" alt="EasyCDlogo" src="https://github.com/user-attachments/assets/8130591b-6982-405d-a7f9-160e4e2bdd5d" />

# ⏱ EasyCooldown - Universal Item Cooldown System
**EasyCooldown** is a lightweight and flexible plugin that allows server owners to set up cooldown systems for virtually any item on any in-game action - without writing a single line of code. Everything is managed through a simple, human-readable configuration file.

Perfect for PvP servers, SkyWars, Survival, Prison, and any other gamemode where item usage balance matters.
## 📬 Contact

Found a bug? Have a feature request? Want to contribute?

Reach me on **Discord**: fanfaiks

I'm open to any feedback, ideas and bug reports. I'll try to get back to you as soon as possible.

## 🔥 Features
22 supported action types to bind cooldowns to:


```
    Right click / Left click with item
    Block placement / Block breaking
    Hitting an entity / Hitting a player
    Killing a player / Killing an entity
    Placing a minecart on rails
    Breaking a vehicle (minecarts, boats)
    Using a Totem of Undying
    Consuming food / potions
    Shooting a bow / crossbow
    Fishing
    Crafting an item
    Enchanting an item
    Opening inventory with item in hand
    Switching held item
    Entering a vehicle
    Interacting with an entity
    Teleporting
    Throwing items
    Using spear with Lunge
```


**4 cooldown display types:**

    🟫 Visual - the classic gray square overlay on the item icon
    💬 Chat - a plain text message
    📊 Action Bar - a message displayed above the hotbar
    ❤️ Boss Bar - a smoothly draining boss bar at the top of the screen

### Additional features:

    ✅ HEX color support (&#RRGGBB) and standard color codes
    ✅ %time% placeholder for remaining cooldown time
    ✅ Blocks damage dealt by weapons on cooldown (swords, axes, bows, crossbows, mace, etc.)
    ✅ Instant cooldown notification when switching to an item in the hotbar
    ✅ /easycd reload command for instant config reload without server restart

## ⚙️ Simple Setup
No complicated syntax - just clean YAML:

**YAML**

```
cooldowns:
  ender_pearl_cd:
    item: ENDER_PEARL
    action: THROW
    duration: 15
    display: ACTIONBAR
    message: "&dEnder Pearl is recharging: &e%time%s"
```


Want to add a cooldown for a new item? Just copy the block, change the values - done. No server restarts, no coding required.
## 📋 Commands & Permissions
Command	Description	Permission
/easycd	Shows the command list
/easycd reload	Reloads the configuration	easycd.reload
## 🛠 Technical Details

    Supported versions: Paper 1.21+
    Dependencies: none
    Soft dependencies: none
    Server load: minimal - the plugin does not use NMS and relies purely on the public Bukkit API

## 💡 Why EasyCD?

Most similar plugins are either bloated with unnecessary features or require custom code extensions. EasyCD was built with one goal in mind - giving server admins maximum flexibility with minimum complexity. One config file, dozens of use cases.
