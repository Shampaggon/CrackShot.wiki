## **Customizable sounds**


## **Special variables**


## **Color codes**
All strings in the configuration support _color codes_. Be sure to make good use of it!

## **Weapon title**
    My_Little_Friend:
This will be the name used to spawn the item using `/shot get <weapon>`, and will be the same name that appears in the list called by `/shot list`. It must be _unique_, must _not_ contain any spaces, and must always be the very first node of _any_ weapon.

Example: To spawn the weapon above, one would type `/shot get my_little_friend`.

## **Item information**
    Item_Information:
        Item_Name: <name>
        Item_Type: <itemID>
        Item_Lore: <line1>|<line2>|<line3>|<line4> ... |<line9001>
        Enchantment_To_Check: <enchantment>-<level>
        Sounds_Acquired: <sound>-<volume>-<pitch>-<delay>
        Hidden_From_List: <true/false>
With the title specified, it's time to move onto the modules! Let's walk through each node in _Item_Information_.

### Item_Name:
The item's _display name_ - the name that the players will see when selecting this item. It is highly recommended that you color the item's name, not only to make it look much fancier, but to prevent players from attempting to replicate weapons by renaming items with anvils!

Example: By using the color-code for _yellow_ `§e`, you can color an item's name: `§eA yellow display name`

### Item_Type:
The _ID_ of the item's type. For example, if you would like the item to be a _Bone_, you would put `Item_Type:352`.

### Item_Lore:
The item's description. This is what players will see when hovering their mouse over the item. To indicate a new line, use a vertical bar `|`.

Example: `Item_Name: §eThis is line one.|§eThis is line two.|§eThis is line three.`

### Enchantment_To_Check:
Allows customized weapons to be brought into arenas run by plugins such as MobArena and PVPArena. An item with this particular enchantment will be automatically converted to its respective weapon, given that its item-ID matches as well.

Example: The configuration for a particular weapon named _Chuck Norris_ has `Enchantment_To_Check: DAMAGE_ALL-2` and `Item_Type: 352`. Any item that has an item-ID of 352 _as well_ as a level 2 Sharpness (DAMAGE_ALL) enchantment will be automatically converted to _Chuck Norris_ upon use.

### Sounds_Acquired:
The sound that is heard whenever a player either _spawns_ this item using `/shot get`, or purchases it through a sign shop.

### Hidden_From_List:
If true, the weapon will be hidden from the list that appears whenever `/shot list` is called.

## **Shooting**
    Shooting:
        Disable: <true/false>
        Right_Click_To_Shoot: <true/false>
        Cancel_Left_Click_Block_Damage: <true/false>
        Delay_Between_Shots: <ticks>
        Recoil_Amount: <amount>
        Projectile_Amount: <amount>
        Projectile_Type: <snowball/arrow/egg/grenade>
        Grenade_Type: <itemID>
        Remove_Arrows_On_Impact:
        Projectile_Speed: <amount>
        Projectile_Damage: <amount>
        Projectile_Incendiary:
            Enable: <true/false>
            Duration: <ticks>
        Bullet_Spread: <amount>
        Reset_Fall_Distance: <true/false>
        Sounds_Shoot: <sound>-<volume>-<pitch>-<delay>

### Disable:
If true, shooting will be disabled entirely. Generally, you would only disable shooting if you decide to turn the weapon into a Riot Shield.

### Right_Click_To_Shoot:
By default, left-click is used to shoot, while right-click is used for the iron sights (zooming in). Enabling this will switch things around. 

Note: In most cases, you would only use right-click to shoot if the weapon is fully-automatic, as holding right-click will cause the player to shoot repeatedly, while holding left-click does not.

### Cancel_Left_Click_Block_Damage:
Players clicking frantically while shooting a weapon may accidentally break blocks. Setting this node to `true` will cancel all block-damage for that particular weapon.

### Delay_Between_Shots:
The duration in ticks that the player must wait before the next shot can be fired.

### Recoil_Amount:
The force by which the shooter will be pushed back for each shot. A negative value will pull the player _forwards_; I'm sure one could use that to their imagination.

Note: Shooting a weapon straight down with `Recoil_Amount: 40` is enough to send the player airborne for quite a lengthy period of time. A value between 1-30 is recommended, but feel free to experiment.

### Projectile_Amount:
The number of projectiles that are launched per shot. For shotguns, this would generally be a value greater than one.

### Projectile_Type:
There are four values that you can input: `snowball`, `egg`, `arrow` and `grenade`. _Arrows_ will completely ignore most of the settings and deal damage based on its own velocity. _Eggs_ are not recommended unless you _really_, _really_ like baby-chickens. _Grenades_ will launch a grenade in the form of a dropped item, which will explode after a specified amount of time. In a nutshell, you should stick with using only `snowball` and `grenade`.

Note: _Grenades_ will use the settings defined in the `Explosions:` module.

### Grenade_Type:
A value is only necessary if `Projectile_Type:` is set to `grenade`, and will be represent the item-ID of the dropped item.

### Remove_Arrows_On_Impact:
If `Projectile_Type:` is set to `arrow`, arrows will be removed _immediately_ upon impact. After all, nobody likes swimming in arrows, especially if a machine-gun has been customized to fire them.

### Projectile_Speed:
The speed of the fired projectile(s). A value from 0-100 is recommended. Anything traveling at a speed above 100 would probably enter another dimension.

### Projectile_Damage:
The amount of damage each bullet will deal. Remember, 2 units of damage equates to one heart. If your mathematics is sub-par, that means a healthy player can take 20 units of damage before dropping dead.

### Projectile_Incendiary:
Incendiary projectiles will light victims on fire. Provide a duration that determines how long the victims should stay alight for, given that `Enable:` is set to `true`.

### Bullet_Spread:
Remember, this is not _accuracy_, this is _spread_. The closer this value is to 0, the more accurate the fired projectiles will be. _A value from 0-10 is recommended._ Input anything above 10 and the bullet would probably fly out the back of the barrel and hit you in the face.

### Reset_Fall_Distance:
Sometimes a firearm's recoil is so great that you can break falls with it. That's what this node is for. If set to `true`, each time this weapon is fired, the shooter's fall-damage will be cleared.

Clarification: Yes. You can now jump off a cliff, fire your gun at the feet _just_ before you hit the ground, and survive the fall!

### Sounds_Shoot:
The sound that is played when the weapon is fired.