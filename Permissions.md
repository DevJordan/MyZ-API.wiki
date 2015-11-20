permissions:

  -MyZ.*:
    description: All MyZ commands.
    default: op
    children:
      MyZ.manager.*: true
      MyZ.npc.*: true
      MyZ.spawn.numbered: true

  MyZ.manager.*:
    description: All MyZ management commands.
    default: false
    children:
      MyZ.manager.spawns: true
      MyZ.manager.config: true
      MyZ.manager.engineer: true
      MyZ.manager.store: true
      MyZ.manager.userdata: true
      MyZ.manager.chests: true
      MyZ.manager.rank: true
      MyZ.manager.spawn_kit: true

  MyZ.shop:
    description: Use the MyZ shop.
    default: true

  MyZ.manager.userdata:
    description: Manage player userdata.
    default: false

  MyZ.manager.store:
    description: Manage the store.
    default: false

  MyZ.manager.spawns:
    description: Manage spawnpoints.
    default: false

  MyZ.manager.config:
    description: Manage the config.
    default: false

  MyZ.manager.engineer:
    description: Manage engineering recipes.
    default: false

  MyZ.manager.chests:
    description: Manage chests.
    default: false

  MyZ.manager.chat:
    description: Manage chat elements.
    default: false

  MyZ.manager.spawn_kit:
    description: Manage MyZ spawn kits.
    default: false

  MyZ.manager.rank:
    description: Manage player ranks.
    default: false
    children:
      MyZ.manager.chat: true

  MyZ.rank.0:
    description: The default MyZ rank.
    default: not-op

  MyZ.rank.100:
    description: The maximum MyZ rank.
    default: op

  MyZ.stats:
    description: Ability to view stats.
    default: true

  MyZ.npc.no:
    description: Don't spawn an NPC when you logout.
    default: false

  MyZ.play:
    description: Play MyZ.
    default: true

  MyZ.npc.*:
    description: All NPC perks.
    default: false
    children:
      MyZ.npc.no: true
      MyZ.npc.loot: true

  MyZ.npc.loot:
    description: Loot other NPCs.
    default: false

  MyZ.spawn.numbered:
    description: Spawn at a numbered spawnpoint.
    default: false