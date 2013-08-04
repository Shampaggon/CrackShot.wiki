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
* `amount` - the amount of items the player will receive.

No weapon will be given if the provided weapon title does not exist in the configuration, or if the player's inventory is full.

#### **Generating weapons**
You can generate a _CrackShot_ weapon using the function:

    generateWeapon(String weaponName)

* `weaponName` - the [weapon title](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#wiki-title) of the weapon you wish to generate.

Returns the ItemStack of the given weapon or null if the given weapon does not exist in the configuration.