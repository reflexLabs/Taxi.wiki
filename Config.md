## [Jump down to clean document](https://github.com/reflexLabs/PassiveMode/wiki/Config#clean-configuration-document)
| Value | Description |
| ------------- | ------------- |
| `version` | Current version of the plugin (do not modify it) |
| `enablePlugin` | Toggle between enable/disable plugin |
| `prefix` | The main prefix will be shown in chat messages |
| `enableSound` | Toggle between enable/disable sounds |
| `toggleByDefault` | Set passive mode to player on first join by default |
| `toggleOnJoin` | Automatic toggle passive mode on join **(`toggleOnJoin=enable` toggle on, `toggleOnJoin=disable` toggle off, `toggleOnJoin=none` Not affect, load the last status recorded)**
| `toggleSound` | Toggle passive mode sound from [Sound](https://helpch.at/docs/1.14/org/bukkit/Sound.html) |
| `firstJoinTimeSound` | First join time sound from [Sound](https://helpch.at/docs/1.14/org/bukkit/Sound.html) |
| `showInfoAboutPlugin` | Toggle between enable/disable showing information about the resource ingame ♥ |
| `toggleCooldown` | Specify a cooldown time between any player toggles (bypass it by give permission `passivemode.toggle.bypass` |
| `disallowedCommands` | List of disallowed commands you want to prevent of passive players to use |
| `basedTime` | Based time section, [learn about it here](https://github.com/reflexLabs/PassiveMode/wiki/Features#based-time) |
| `basedTime.enable` | Enable/disable basedTime feature |
| `basedTime.firstJoinTime` | Player who joined for the first time will get the specified amount of passive time |

# Perks Section
| Value | Description |
| ------------- | ------------- |
| `title` | Represent the Perks GUI menu title |
| `slots` | Represent the slots in Perks GUI menu |
| `fillEmptySlots` | Fill the empty slots in the GUI or not |
| `fillMaterial` | Whatever material would you like to fill with |
| `fillMaterialID` | Material ID |
| `exitTitle` | Represent the exit button title |
| `exitSlot` | Represent the exit button slot on GUI |
| `exitMaterial` | Whatever material would you like to use as an exit button |
| `exitMaterialID` | Material ID |
| `doesHavePerk` | Status lore in Perks GUI (Player does have the perk) |
| `doesHavePerkMaterial` | Whatever material would you like to illustrate with |
| `doesHavePerkMaterialID` | Material ID |
| `doesntHavePerk` | Status lore in Perks GUI (Player doesn't have the perk) |
| `doesntHavePerkMaterial` | Whatever material would you like to illustrate with |
| `doesntHavePerkMaterialID` | Material ID |

> To get information about the perks section, [please check out this page.](https://github.com/reflexLabs/PassiveMode/wiki/Perks)

## Clean Configuration Document
```
passivemode:
  version: v1.0
  settings:
    enablePlugin: true
    prefix: '&7&lPassiveMode »'
    enableSound: true
    toggleByDefault: true
    toggleOnJoin: none
    toggleSound: UI_BUTTON_CLICK
    firstJoinTimeSound: ENTITY_PLAYER_LEVELUP
    showInfoAboutPlugin: true
    toggleCooldown: 10
    disallowedCommands:
    - warp
    - tpa
  basedTime:
    enabled: true
    firstJoinTime: 60
  messages:
    toggledMessage: '{status}'
    formatStatusOn: '&a&lENABLED'
    formatStatusOff: '&c&lDISABLED'
    unknownCommand: '&cUnknown command, use &7/psmd help'
    toggleCooldownMessage: '&c&lSorry!&c You can toggle back again in &f&l{seconds}s'
    notAvailable: '&c&lSorry!&c This option aren''t available currently.'
    isOffline: '&c&lSorry!&c This aren''t online currently.'
    noPermission: '&cYou do not have permission to do that.'
    reloadMessage: '&a{reloaded} have been reloaded successfully!'
    saveMessage: '&6Configuration files have been saved successfully!'
    giveTimeMessage: '&aYou gave &f&l{player} &2&l{time} &asuccessfully!'
    takeTimeMessage: '&fcYou took from &f&l{player} &2&l{time} &csuccessfully!'
    resetTimeMessage: '&6You reset &f&l{player} &6time balance successfully!'
    setTimeMessage: '&6You set &f&l{player} &6balance to &2&l{time} &6successfully!'
    basedTimeMessage: '&c&lSorry! &7&lPassiveMode &ccurrently not based on time.'
    noSuchPerk: '&c&lSorry! &cNo such available perk.'
    playerDoesHavePerk: '&c&lSorry! &cThat player does have this perk already.'
    playerDoesntHavePerk: '&c&lSorry! &cThat player doesn''t have this perk.'
    noTimeMessage: '&c&lSorry! &cYou ran out of time!'
    passiveStatementMessage: '&c&lSorry! &cYou {statement} in passive mode!'
    selfTransfer: '&c&lSorry! &cYou can''t transfer Time to yourself.'
    transferMessage: '&a&l{sender} &7&l» &e&l{receiver} &6&l{time}s'
    tookTimeMessage: '&6&l-{time}s'
    gaveTimeMessage: '&a&l+{time}s'
    balanceTimeMessage: '&a&l+{time}s'
    firstJoinTimeMessage: '&aYou joined for the &a&lfirst time, &aYou received &a&l{time}&a
      minutes!'
    perks:
    title: '&5&lPerks'
    slots: 9
    fillEmptySlots: true
    fillMaterial: BLACK_STAINED_GLASS_PANE
    fillMaterialID: 0
    exitTitle: '&c&lExit'
    exitSlot: 8
    exitMaterial: Iron_Door
    exitMaterialID: 0
    doesHavePerk: '&a&lAvailable'
    doesHavePerkMaterial: Sunflower
    doesHavePerkMaterialID: 0
    doesntHavePerk: '&c&lUnavailable'
    doesntHavePerkMaterial: Barrier
    doesntHavePerkMaterialID: 0
  perks:
      TakingDamage:
        name: '&6&lTaking Damage By Any Cause'
        description:
        - '&7Will prevent those'
        - '&7following damage causes:'
        - ' '
        - '{attributes}'
        attribute:
        - ENTITY_ATTACK
        - ENTITY_EXPLOSION
        - CONTACT
        - FALL
        - FIRE_TICK
        - LAVA
        - PROJECTILE
        - POISON
      TakingDamageByPlayer:
        name: '&c&lTaking Damage By Any Player'
        description:
        - '&7Will prevent any'
        - '&7player damage cause.'
      ExecuteChatMessage:
        name: '&3&lExecute Chat Messages'
        description:
        - '&7Will allow you to'
        - '&7use in passive mode chat.'
      ExecuteAnyCommand:
        name: '&e&lExecute Any Command'
        description:
        - '&7Will allow you to execute'
        - '&7any command in passive mode.'
```