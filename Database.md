## Waypoints Database [Jump down to clean document](https://github.com/reflexLabs/Wiki/wiki/Database#clean-database-document)
| Value | Description |
| ------------- | ------------- |
| `enabled` | **Toggle whether waypoint available for players** |
| `title` | **Waypoint's title** |
| `material` | **Waypoint's material, can use regular [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html), or head texture with `head-[TEXTURE_URL_HERE]`** (Find head textures from [MC-Heads](https://minecraft-heads.com/)), Use section Other > Value for versions 1.13 and above, Minecraft-URL [fully url with `http://`] for 1.12.2 and below) |
| `materialID` | **Waypoint's material ID if needed** |
| `price` | **Waypoint's price, 0 to disable any charge** |
| `lore` | **Waypoint's lore** |
| `location` | **Like Dah?** |

## Clean Database Document

```
casino:
    enabled: true
    title: '&6&lCASINO'
    material: head-eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYjA0NThkNThjMDMwY2ZhYmQ4YjE5ZTQ5NDRiYmUyODYwZjY2MTdhNzdlYzZjOTQ4ODU5M2UyYTQ3M2RiNjc1OCJ9fX0=
    materialID: 0
    price: 250.0
    lore: []
    location:
      ==: org.bukkit.Location
      world: world
      x: 594.4514774420408
      y: 66.0
      z: -1617.5165791920178
      pitch: -0.4501883
      yaw: -89.95874
```