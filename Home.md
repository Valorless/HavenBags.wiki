## A new wiki has finally been created https://valorless.gitbook.io/havenbags !
<br>

Welcome to the HavenBags wiki!<br>
<br>

## About
Create shulker-like bags of varying sizes bound to a player, or accessible by anyone.


## Helpful Features
### - Custom Bag Crafting
You can create custom crafting recipes to allow players to craft bags.<br>
These are specified and enabled in `plugins/HavenBags/recipes.yml`.
<details>
<summary>Recipe Examples</summary>

![](https://proxy.spigotmc.org/a38eafd9b19d429f2047eea5ae36378289f7b93a?url=https%3A%2F%2Fi.gyazo.com%2F261ccfa2cf988d6addb7eb4678b6a036.png)
![](https://proxy.spigotmc.org/967756a13e7e42ce7352efd7e71ba1a326a004e0?url=https%3A%2F%2Fi.gyazo.com%2F476bcbdfa7463418b9de144b4e2acbb5.png)

The crafting is not very advanced, and will not be expanded upon. Sorry.
</details>

### - Placement Blocker
To avoid bags being placed down and the data destroyed, bags are unable to be placed down.

### - Dupe Prevention
If multiple of the same bags are detected, a warning will be sent in the console, and one of the players will have their bag forcefully closed.

### - Bag Protection (Optional)
Bags cannot be destroyed by things such as fire, lava and cactus.<br>
Among other things.<br>
You can disable this option any time in the config file.
<details>
<summary>GIFs</summary>

![](https://proxy.spigotmc.org/8d9d88370bbfbac7c5bf6f722e75fb60a77d751a?url=https%3A%2F%2Fhaven.netherrain.net%2Fmedia%2Fspigotmc%2Fhavenbags%2Fhavenbags-protection-gif-1.gif)

Even the mighty Spicy Water stands no chance again the power of the bag!

![](https://proxy.spigotmc.org/848aea6a7e416ed2d084863c654e2775d844cc8a?url=https%3A%2F%2Fhaven.netherrain.net%2Fmedia%2Fspigotmc%2Fhavenbags%2Fhavenbags-protection-gif-2.gif)
</details>

# Commands
| Command | Description | 
| --- | --- |
| `/havenbags rename <value>` | Rename the bag in your hand.<br>You cannot rename any bags you aren't bound to.<br>(Supports Hex. Leave value empty to reset.) |
| `/havenbags create <size>` | Create a new bag. |
| `/havenbags create ownerless <size>` | Create a new ownerless bag. |
| `/havenbags give <player> <size>` | Give player a bag. |
| `/havenbags give <player> ownerless <size>` | Give player an ownerless bag. |
| `/havenbags restore <player>` | Shows a list of bags by that player. |
| `/havenbags restore <player> <bag-uuid>` | Gives a copy of the bag. stored on the server. |
| `/havenbags preview <player>` | Shows a list of bags by that player. |
| `/havenbags preview <player> <bag-uuid>` | Preview a copy of the bag stored on the server. |
| `/havenbags reload` | Reloads config.yml, lang.yml, recipes.yml. |

_All commands can be shortened to /bags & /bag_

# Permissions
| Permission| Description | 
| --- | --- |
| `havenbags.*` | Gives all HavenBags permissions. |
| `havenbags.use` | Allows you to use bags. |
| `havenbags.rename` | Allows you to rename bags.<br>Without havenbags.bypass, you can only rename your own bags. |
| `havenbags.create` | Allows you to create bags. |
| `havenbags.give` | Allows you to give bags. |
| `havenbags.restore` | Allows you to restore bags. |
| `havenbags.bypass` | Allows you to bypass ownership locks. |
| `havenbags.preview` | Allows you to preview a copy of a bag, and take their content. |
| `havenbags.reload` | Allows you to reload the plugin. |

# Pages:
* [Bag Data in plugins not updated from Usernames to UUIDs.](https://github.com/Valorless/HavenBags/wiki/Bag-Data-in--plugins-not-updated-from-Usernames-to-UUIDs.)
* [HTTP 400 Error](https://github.com/Valorless/HavenBags/wiki/HTTP-400-Error)
