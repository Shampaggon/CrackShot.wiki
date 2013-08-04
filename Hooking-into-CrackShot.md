## **░ CrackShot API**
#### **Getting started**
* Import _CrackShot_ into your libraries.
* Import the CSDirector class: `import com.shampaggon.crackshot.CSDirector;`
* `CSDirector CrackShotAPI = (CSDirector) Bukkit.getServer().getPluginManager().getPlugin("CrackShot");` and so forth.

#### **Spawning weapons**
You can give _CrackShot_ weapons directly to players using the function:

    giveWeapon(Player player, String weaponName, int amount)

* `player` - the player who will receive the item(s).
* `weaponName` - the weapon title of the weapon the player will receive.
* `amount` - the amount of items the player will receive.

Given that you are using the variable _CrackShotAPI_, an example usage would be:

    CrackShotAPI.giveWeapon(player, "Deagle", 1);

...which would give the player the [default weapon](https://github.com/Shampaggon/CrackShot/wiki/Default-weapons) _Desert Eagle_.

#### **Generating weapons**
You can generate a _CrackShot_ weapon using the function:

    generateWeapon(String weaponName)

* `weaponName` - the weapon title of the weapon you wish to generate.

Returns the ItemStack of the given weapon or null if the given weapon does not exist in the configuration.