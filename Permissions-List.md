## Factions Permissions Kits
|     Kit    |                                  Abilities                                 |         Permission(s)         |
|:----------:|:--------------------------------------------------------------------------:|:-----------------------------:|
| Admin         | All factions permissions to handle anything inside of SaberFactions             | `factions.kit.admin` OR `factions.*` |
| \(Full\)Mod   | All factions permissions **except** configuration modification/persistance       | `factions.kit.mod`                   |
| HalfMod       | Claiming, Bypassing, Kicking and factions ChatSpy for ANY faction                | `factions.kit.halfmod`               |
| FullPlayer    | Regular factions player without some enhanced feature permissions                | `factions.kit.fullplayer`            |
| HalfPlayer    | Regular factions player without creation and title permissions                   | `factions.kit.halfplayer`            |
| FullMoney     | Same as StandardMoney except with the ability to withdraw money from any faction | `factions.money.*`                   |
| StandardMoney | Standard set of economy permissions for players                                  | `factions.money.kit.standard`        |

<details><summary>Raw Kit Permissions</summary>

### Faction Permission Kits

```
factions.kit.admin:
  description: All faction permissions.
  children:
    factions.reserve: true
    factions.kit.mod: true
    factions.config: true
    factions.convert: true
    factions.lock: true
    factions.reload: true
    factions.save: true
    factions.modifypower: true
    factions.ahome: true
    factions.setmaxvaults: true
    factions.convertconfig: true
factions.*:
  description: This is just an alias for factions.kit.admin
  children:
    factions.convertconfig: true
    factions.kit.admin: true
```

```
factions.kit.mod:
  description: All faction permissions but configuration and persistance.
  children:
    factions.kit.halfmod: true
    factions.disband.any: true
    factions.setpeaceful: true
    factions.setpermanent: true
    factions.setpermanentpower: true
    factions.powerboost: true
    factions.sethome.any: true
    factions.money.*: true
    factions.join.any: true
    factions.join.others: true
    factions.admin.any: true
    factions.mod.any: true
```

```
factions.kit.halfmod:
  description: Zones, bypassing, kicking, and chatspy
  children:
    factions.kit.fullplayer: true
    factions.managesafezone: true
    factions.managewarzone: true
    factions.bypass: true
    factions.kick.any: true
    factions.ownershipbypass: true
    factions.chatspy: true
    factions.show.bypassexempt: true
```

```
factions.kit.fullplayer:
  default: true
  description: Can also create new factions and use title colors.
  children:
    factions.kit.halfplayer: true
    factions.create: true
    factions.title.color: true
```

```
factions.kit.halfplayer:
  description: Can do all but create factions.
  children:
    factions.audit: true
    factions.drain: true
    factions.wild: true
    factions.missions: true
    factions.tntfill: true
    factions.shop: true
    factions.permissions: true
    factions.setdiscord: true
    factions.discord: true
    factions.paypal: true
    factions.setpaypal: true
    factions.admin: true
    factions.autoclaim: true
    factions.promote: true
    factions.chat: true
    factions.claim: true
    factions.claim.line: true
    factions.claim.radius: true
    factions.deinvite: true
    factions.description: true
    factions.disband: true
    factions.help: true
    factions.home: true
    factions.invite: true
    factions.join: true
    factions.kick: true
    factions.leave: true
    factions.list: true
    factions.map: true
    factions.mod: true
    factions.money.kit.standard: true
    factions.noboom: true
    factions.open: true
    factions.owner: true
    factions.ownerlist: true
    factions.power: true
    factions.power.any: true
    factions.relation: true
    factions.sethome: true
    factions.show: true
    factions.stuck: true
    factions.tag: true
    factions.toggletitles: true
    factions.title: true
    factions.version: true
    factions.unclaim: true
    factions.unclaimall: true
    factions.scoreboard: true
    factions.showinvites: true
    factions.seechunk: true
    factions.monitorlogins: true
    factions.top: true
    factions.togglealliancechat: true
    factions.mapheight: true
    factions.ban: true
    factions.fly: true
    factions.tnt: true
    factions.checkpoint: true
    factions.rules: true
    factions.setwarp: true
    factions.warp: true
    factions.banner: true
    factions.vault: true
    factions.getvault: true
```

### Economy Permission Kits

```
factions.money.kit.standard:
    factions.money.balance
    factions.money.balance.any
    factions.money.deposit
    factions.money.withdraw
    factions.money.f2f
    factions.money.f2p
    factions.money.p2f

factions.money.*:
    factions.money.kit.standard
    factions.money.balance.any
    factions.money.deposit
    factions.money.withdraw
    factions.money.withdraw.any
    factions.money.f2f
    factions.money.f2p
    factions.money.p2f
```

</details>

## Full permission list

|            Permission           |                           Description                           |
|:-------------------------------:|:---------------------------------------------------------------:|
|         `factions.admin`        |             Hand over your admin rights to a faction            |
|       `factions.admin.any`      |    Give or revoke admin status for any player in any faction    |
|       `factions.announce`       |             Announce things to your faction members             |
|       `factions.autoclaim`      |                Auto-claim land as you walk around               |
|        `factions.bypass`        |                     Toggle admin bypass mode                    |
|         `factions.chat`         |                         Change chat mode                        |
|        `factions.chatspy`       |                     Enable faction chat spy                     |
|         `factions.claim`        |               Claim the chunk you are standing in               |
|     `factions.claim.radius`     |                  Claim chunks in a large radius                 |
|        `factions.config`        |                    Change a conf.json setting                   |
|        `factions.create`        |                       Create a new faction                      |
|       `factions.deinvite`       |                   Remove a pending invitation                   |
|      `factions.description`     |                  Change the faction description                 |
|        `factions.disband`       |               Disband the faction the player is in              |
|      `factions.disband.any`     |  Disband another faction (Ignores faction-specific permissions) |
|         `factions.help`         |                       Display a help page                       |
|         `factions.home`         |                   Teleport to the faction home                  |
|        `factions.invite`        |                 Invite a player to your faction                 |
|         `factions.join`         |                          Join a faction                         |
|       `factions.join.any`       |          Join any faction (Bypasses invitation system)          |
|      `factions.join.others`     |               Force another user to join a faction              |
|         `factions.kick`         |                 Kick a player from your faction                 |
|       `factions.kick.any`       |                   Kick anyone from any faction                  |
|         `factions.leave`        |                        Leave your faction                       |
|         `factions.list`         |                   View a list of all factions                   |
|         `factions.lock`         |             Lock all writable configuration options             |
|    `factions.managesafezone`    | Claim land for the safezone and build & destroy in the safezone |
|     `factions.managewarzone`    |  Claim land for the warzone and build & destroy in the warzone  |
|          `factions.map`         |       Show the territory map, and set optional auto-update      |
|          `factions.mod`         |                 Give or revoke moderator rights                 |
|        `factions.mod.any`       |  Give or revoke moderator rights for any player in any faction  |
|     `factions.money.balance`    |               Show your faction's current balance               |
|   `factions.money.balance.any`  |                Show any faction's current balance               |
|     `factions.money.deposit`    |                Deposit money into a faction bank                |
|    `factions.money.withdraw`    |              Withdraw money from your faction bank              |
|  `factions.money.withdraw.any`  |                 Withdraw money from any faction                 |
|       `factions.money.f2f`      |            Transfer money from one faction to another           |
|       `factions.money.f2p`      |     Transfer money from the faction bank to a player's bank     |
|       `factions.money.p2f`      |     Transfer money from a player's bank to a faction's bank     |
|        `factions.noboom`        | Toggle explosions in your faction land (Peaceful factions only) |
|         `factions.open`         |              Toggle invitation requirement to join              |
|         `factions.owner`        |                 Set membership of claimed chunk                 |
|       `factions.ownerlist`      |                  List owner(s) of claimed chunk                 |
|    `factions.ownershipbypass`   |         Bypass ownership restrictions within owned land         |
|      `factions.setpeaceful`     |                 Designate a faction as peaceful                 |
|     `factions.setpermanent`     |                 Designate a faction as permanent                |
|   `factions.setpermanentpower`  |                Set permanent power for a faction                |
|         `factions.stuck`        |         Teleports the executor outside a faction's land         |
|         `factions.power`        |             Show information about a player's power             |
|       `factions.power.any`      |                Show another player's power level                |
|      `factions.powerboost`      |    Apply permanent power bonus/penalty to a player or faction   |
|       `factions.relation`       |              Set relation wish with another faction             |
|        `factions.reload`        |                  Reload data file(s) from disk                  |
|         `factions.save`         |                      Save all data to disk                      |
|        `factions.sethome`       |                       Set the faction home                      |
|      `factions.sethome.any`     |               Set the faction home for any faction              |
|         `factions.show`         |                     Show faction information                    |
|   `factions.show.bypassexempt`  |                 Show exempt faction information                 |
|          `factions.tag`         |                      Change the faction tag                     |
|         `faction.title`         |              Set or remove a player's faction title             |
|      `factions.title.color`     |                Use color codes in faction titles                |
|        `factions.version`       |                  See the version of the plugin                  |
|        `factions.unclaim`       |              Unclaim the chunk you are standing in              |
|      `factions.unclaimall`      |                Unclaim **all** your faction land                |
|      `factions.scoreboard`      |                  Ability to toggle scoreboards                  |
|      `factions.showinvites`     |               Show pending invites to your faction              |
|       `factions.seechunk`       |         See the borders of the chunk you are standing in        |
|        `factions.setwarp`       |                        Set a faction warp                       |
|         `factions.warp`         |               Access and teleport to faction warps              |
|      `factions.modfypower`      |                  Modify another player's power                  |
|     `factions.monitorlogins`    |     Monitor the joining and leaving of your faction members     |
|      `factions.claim.line`      |                         Claim in a line                         |
|          `factions.top`         |                          Sort factions                          |
|  `factions.togglealliancechat`  |                 Toggle alliance chat on and off                 |
| `factions.dontlosepoweroffline` |                Don't lose power for being offline               |
|         `factions.ahome`        |          Ability to send players to their faction home          |
|    `factions.autoleavebypass`   |                         Bypass autoleave                        |
|         `factions.vault`        |                       Access faction vault                      |
|      `factions.setmaxvault`     |       Set the maximum amount of vaults a faction can have       |
|       `factions.mapheight`      |                     Set the `/f map` height                     |
|          `factions.ban`         |                    Ban players from a faction                   |
|          `factions.fly`         |                      Allow use of `/f fly`                      |
|         `factions.rules`        |          Add/remove/set/view rules for your own faction         |
|      `factions.checkpoint`      |             Set or teleport to a faction checkpoint             |
|          `factions.tnt`         |                  Add/take from faction TNT bank                 |
|         `factions.near`         |               See a list of nearby faction members              |
|       `factions.upgrades`       |                    Open faction upgrade menu                    |
|        `factions.freecam`       |                      Enable/disable freecam                     |
|       `factions.getvault`       |                      Get faction vault item                     |
|       `factions.coleader`       |                   Grant/revoke coleader status                  |
|       `factions.tpbanner`       |                    Teleport to faction banner                   |
|        `factions.banner`        |                     Create a faction banner                     |
|       `factions.killholos`      |                     Kill invisible holograms                    |
|        `factions.stealth`       |                    Enter faction stealth mode                   |
|        `factions.coords`        |              Broadcast your coordinates to a player             |
|         `factions.chest`        |                Open virtual shared faction chest                |
|    `factions.paypal.viewall`    |                  View other factions' paypal ID                 |
|        `factions.paypal`        |              Set/view your own faction's paypal ID              |
|        `factions.claimat`       |          "Click-to-claim" permission node for `/f map`          |

<details><summary>Raw permission list for copy-paste</summary>

```
factions.check
factions.admin
factions.admin.any
factions.setstrikes
factions.spam
factions.viewchest
factions.grace
factions.invsee
factions.missions
factions.alts
factions.announce
factions.autoclaim
factions.bypass
factions.lookup
factions.chat
factions.chatspy
factions.claim
factions.claim.radius
factions.config
factions.convert
factions.create
factions.deinvite
factions.setdiscord
factions.discord
factions.description
factions.disband
factions.disband.any
factions.help
factions.home
factions.homes.bypass
factions.invite
factions.join
factions.join.any
factions.join.others
factions.kick
factions.kick.any
factions.leave
factions.list
factions.lock
factions.lockspawners
factions.managesafezone
factions.managewarzone
factions.map
factions.mod
factions.mod.any
factions.money.balance
factions.money.balance.any
factions.money.deposit
factions.money.withdraw
factions.money.withdraw.any
factions.money.f2f
factions.money.f2p
factions.money.p2f
factions.money.balance
factions.money.balance.any
factions.money.deposit
factions.money.withdraw
factions.money.f2f
factions.money.f2p
factions.money.p2f
factions.money.kit.standard
factions.money.balance.any
factions.money.deposit
factions.money.withdraw
factions.money.withdraw.any
factions.money.f2f
factions.money.f2p
factions.money.p2f
factions.noboom
factions.open
factions.owner
factions.ownerlist
factions.ownershipbypass
factions.setpeaceful
factions.setpermanent
factions.setpermanentpower
factions.stuck
factions.setpaypal
factions.power
factions.power.any
factions.powerboost
factions.relation
factions.reload
factions.save
factions.sethome
factions.sethome.any
factions.show
factions.show.bypassexempt
factions.tag
factions.title
factions.title.color
factions.version
factions.unclaim
factions.unclaimall
factions.scoreboard
factions.showinvites
factions.seechunk
factions.setwarp
factions.warp
factions.modifypower
factions.monitorlogins
factions.claim.line
factions.top
factions.togglealliancechat
factions.dontlosepoweroffline
factions.ahome
factions.autoleavebypass
factions.vault
factions.setmaxvault
factions.mapheight
factions.ban
factions.fly
factions.rules
factions.checkpoint
factions.tnt
factions.near
factions.upgrades
factions.getvault
factions.coleader
factions.tpbanner
factions.banner
factions.killholos
factions.stealth
factions.focus
factions.coords
factions.chest
factions.claimat
factions.paypal.viewall
factions.paypal
factions.showclaims
```

</details>