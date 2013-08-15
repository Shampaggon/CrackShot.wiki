## **░ CrackShot API**
#### **Getting started**
* Import _CrackShot_ into your libraries.
* Import the CSDirector class: `import com.shampaggon.crackshot.CSDirector;`
* `CSDirector CrackShotAPI = (CSDirector) Bukkit.getServer().getPluginManager().getPlugin("CrackShot");` and so forth.

#### **Spawning weapons**
You can give _CrackShot_ weapons directly to players using the function:

    giveWeapon(Player player, String weaponName, int amount)

* `player` - the player who will receive the item(s).
* `weaponName` - the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon the player will receive.
* `amount` - the amount the player will receive.

No weapon will be given if the provided weapon title does not exist in the configuration, or if the player's inventory is full.

#### **Generating weapons**
You can generate a _CrackShot_ weapon using the function:

    generateWeapon(String weaponName)

* `weaponName` - the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon you wish to generate.

Returns the ItemStack of the given weapon or null if the given weapon does not exist in the configuration.

#### **Events - WeaponShootEvent**
This event is called when a player uses a _CrackShot_ weapon to fire any of the [9 supported projectiles](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#projectile_type).

* Methods:
  * getPlayer() - Returns the player involved in this event.
  * getProjectile() - Returns the fired projectile as an Entity, or null if the projectile is of the _energy_ type.
  * getWeaponTitle() - Returns the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon this projectile was fired from.