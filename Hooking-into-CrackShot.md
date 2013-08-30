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

#### **WeaponShootEvent**
This event is called when a player uses a _CrackShot_ weapon to fire any of the [9 supported projectiles](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#projectile_type).

* Methods:
  * getPlayer() - Returns the Player involved in this event.
  * getProjectile() - Returns the fired projectile as an Entity, or null if the projectile is of the _energy_ type.
  * getWeaponTitle() - Returns the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon involved in this event.

#### **WeaponDamageEntityEvent (Unreleased)**
This event is called when an entity is damaged by a projectile or explosion caused by a _CrackShot_ weapon.

* Methods:
  * getDamager() - Returns the damager as an Entity.
          * This entity could be a Projectile, Player or TNTPrimed object depending on whether or not the damage was caused by a projectile (direct impact), melee attack or explosion.
          * If the damage was caused by an _energy_ or _splash_ projectile, this entity would be a Player object.
  * getPlayer() - Returns the Player involved in this event, or null if the player is offline.
  * getVictim() - Returns the victim as an Entity.
  * getWeaponTitle() - Returns the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon involved in this event.
  * getDamage() - Returns the amount of damage caused by this event.
  * isBackstab() - Checks if the event was a backstab.
  * isCancelled() - Gets the cancellation state of this event.
  * isCritical() - Checks if the event was a critical hit.
  * isHeadshot() - Checks if the event was a headshot.
  * setCancelled() - Sets the cancellation state of this event.
  * setDamage() - Sets the amount of damage caused by this event.