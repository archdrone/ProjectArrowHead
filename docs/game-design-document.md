# Project ArrowHead — Game Design Document

Nov 9, 2026 · @Jason

## Vision & pitch

ArrowHead is an open-world RPG built to grow into an MMO. Every system should serve the core fantasy and the three design pillars.

- **One-line hook:** You are one of thousands of explorers and settlers landing on the shores of a newly discovered continent. You choose an allegiance that shapes your starting experience.
- **Core fantasy:** a pioneer in an unclaimed land, one of many, whose discoveries and choices help decide who controls the new continent. Not a lone chosen hero.
- **Target audience:** players of older MMOs, for whom the leveling journey is the fun, not the rush to endgame. Many get only a couple of hours a week to play, so progress must feel meaningful in short sessions.
- **Platform:** PC only.
- **Comparable games:** the central inspiration is a classless Classic World of Warcraft: the seamless world, the journey-focused leveling and the ghost run, without fixed classes.
- **What makes it different:** gameplay that isn't only combat. Training a skill involves challenges suited to its stat; for example, Intellect skills use word or shape puzzles. Examples for every stat are in the Stats table.

### Design pillars

The pillars are the rules used to say no to features.

1. **No saviors. The only protagonist is the world itself.** Lore is decentralized: many smaller stories, not one central thread where the player is the savior. Even threats like the demigod are faced as a community.
2. **Every gain has a cost.** Progress closes doors, especially in the skill system: training raises some stats and risks lowering others, so every character is shaped by what they gave up.
3. **Community enriches the world but doesn't block it.** Player economies and specialization push players to trade and work together, but there is always room for solo play: no core path requires a group or a guild.

## Scope

ArrowHead starts small, with a client–server architecture from day one. The first version runs on smaller persistent shared servers, and the server owns all game state, so the game can grow toward a full MMO without a rebuild. Moving from single-player to MMO later would usually mean rebuilding the game.

The options considered:

| Option | What it means | Main cost | Main risk |
| --- | --- | --- | --- |
| Single-player open world | All state on the player's machine | Content volume (world, quests) | Competing with big-budget open worlds |
| Co-op (2–8 players) | One player hosts, or a small dedicated server | Network sync for combat and quests | Quest and progression design for groups |
| Shared-world / survival-style servers (chosen starting point) | Persistent servers of \~50–200 players | Server hosting, persistence, anti-cheat | Retention needs player-driven goals |
| Full MMO (long-term goal) | Thousands per world, always online | Backend team, live ops, ongoing content | Very high cost; most MMOs fail to keep players |

## World & setting

Thousands of settlers from rival kingdoms land on a newly discovered continent that holds a forgotten history, a sleeping mad demigod, and the crystallized blood of a murdered goddess.

- **Central conflict:** ages ago, a mad demigod drove the civilized peoples from this continent. That history is lost; no one arriving knows it. The demigod now sleeps. The continent holds untouched wilderness, ruins of the old civilization, supernatural forces, and native peoples who are twisted, corrupted versions of the civilized races. Some native villages are friendly.
- **Factions:** each player picks an allegiance at the start. An allegiance sets the starting area and gives one unique advantage, such as exclusive crafting recipes. Players and NPCs of rival allegiances attack each other on sight. There are three major kingdoms plus the neutral merchants. Each kingdom has its own flavor, and none is plainly good or evil. The merchants get no unique advantage but can enter every allegiance's cities safely. Any player can change allegiance later, with a penalty.
- **History:** only what the player will actually find or feel in play.

Open questions:

- What genre and tone, beyond the morally grey kingdoms and the dark lore?
- What does the name "ArrowHead" refer to in the world?
- What are the starting regions or biomes, and what makes each distinct to play in?
- What penalty comes with changing allegiance?

### Lore: the mother goddess and Fulcrum

1. A Gaia-like mother goddess was brutally murdered by her own children.
2. Her death brought life to the world. Her blood crystallized into **Fulcrum**, the ore that powers all magic.
3. The demigod, one of her original children, went mad with grief. Ages ago, he drove the civilized peoples from the continent.
4. He now sleeps. His dreaming rage corrupts the continent's creatures and twisted the natives.
5. The settlers arrive knowing none of this, and begin mining his mother's blood.

Open questions:

- Was the demigod one of the mother goddess's murderers, or did he try to save her?
- What happened to her other children?
- Does mining Fulcrum disturb the demigod's sleep?
- Why were the friendly natives spared, and what do they know about the past?

### Allegiances

| Allegiance | Flavor | Situation at home | Unique advantage |
| --- | --- | --- | --- |
| Kingdom 1 (name TBD) | Medieval / Arthurian | A rebellion is brewing, and the expansion effort is draining the royal treasury | TBD |
| Kingdom 2 (name TBD) | Victorian, more modern; ruled by a council of nobles, no single monarch | Infighting on the council sends conflicting orders to the colony | TBD |
| Askaverr | Viking-like; violence and conquest are the guiding philosophy, held in check by their own code of morals and honor. Founded by the Vidari, though today it is open to other races too. Theme: subverts the fantasy idea that nature means peace. To them, nature is beautiful and violent at once, like storms, predators and wildfire, and conquest is as natural as a forest fire | TBD | TBD |
| Merchants (neutral) | Trading faction; open to every race | No city of their own; they operate from the kingdoms' cities | None; safe entry to every allegiance's cities, a choice of starting shore, and discounts at neutral settlements |

Open questions:

- What is each kingdom's unique advantage, and is it one big perk or several small ones? Starting ideas: Arthurian = heavy armor and fortifications; Victorian = firearms and clockwork tools; Viking-like = longships and raiding gear. Best settled once tech and game systems are defined.
- Do rival allegiances' unique recipes reach other players through trade, or are they locked to members?
- The kingdoms sit at different tech levels (medieval vs. Victorian). Does that show up in weapons and gear, e.g. swords vs. early firearms, and how is it balanced?
- Why did each kingdom cross the sea, and what is the Viking-like kingdom's situation at home?

### Races

There are six playable races, and all six have a player story. Every race has a name and a clear inspiration. The corrupted natives are twisted versions of the civilized races.

Races and allegiances are mixed: each race can join some allegiances but not others, and no allegiance is built around a single race.

Each race has a player story: how a player who chooses it wants their character to be seen. Stories describe appeal and identity only; no race has stat bonuses or mechanics yet. Each race's story should name a kind of player the others don't already serve.

| Race | Inspiration | Player story |
| --- | --- | --- |
| Humans | — | *As a player who wants a familiar, grounded character, I choose a human so I can focus on the world and my choices without the race defining who I am.* Suits newer players, roleplayers who want to see themselves in the world, and anyone who wants a blank slate for any build. |
| Tytonar | Fills the gnome-like role. Short, stocky and bipedal, the result of Fulcrum experiments on owls. Faces inspired by barn owls, and three fingers per hand. Naturally, intensely curious; they build wondrous machines | *As a player who wants to be seen as clever and quick-witted, I choose this race so others notice my sharp mind before my small size, and learn not to underestimate me.* Suits players who like being the smart one in the group, the small-but-mighty fantasy, and playing a curious tinkerer or scholar. |
| Joj'Uk | A mix of gibbon and WoW-style troll: tall and lanky, with long arms (close to a gibbon's), large black eyes, and a snout with small tusks jutting up from the lower lip. The original natives of several of the kingdoms' island nations; now integrated into society, but they still keep a primal touch | *As a player who wants to be seen as tall, wiry and impossible to keep down, I choose this race so I stand out in any crowd: lanky, quick on my feet, and still standing after hits that would drop anyone else.* Suits players who like a striking, unusual silhouette, being known as the survivor, and playing the misunderstood outsider. |
| Tahrok | A minotaur based on a mountain goat rather than a bull. A tribal culture that lives in the mountains. They have no allegiance of their own; members come down from the mountains and serve various factions as mercenaries. Real-world inspirations: the ibex and the tahr | *As a player who wants to be the looming presence in any fight, I choose this race so I can rely on raw strength and sheer size. I'm not the fastest or the cleverest, but when I arrive, everyone notices.* Suits players who favor power over speed and wit: heavy weapons and armor, deliberate hard-hitting combat, holding the line, and roleplaying a gentle giant or an intimidating one. |
| Vidari | Nymph-like and nature-based: tall and elegant, with branch-like horns and large eyes. Ritual tattoos in an original style that draws on Celtic knotwork, Nordic runes and tribal designs. Fills the role elves usually play (beauty, grace, allure) without pointy ears. In the lore, this race founded the Viking-like kingdom of Askaverr, whose runes come from their tattoos | *As a player who wants to be seen as attractive and charismatic, I choose this race so my character is striking, magnetic and hard to ignore, whether I'm charming a merchant, leading a group or simply walking into a city.* Suits players who love appearance and customization, social and Charisma-driven play (bartering, persuasion, leadership), and roleplay where being admired is part of the fun. |
| Worm-Borne | A colony of carnivorous carrion worms that infests the human lands. The queen burrows into a fresh corpse and eats its innards and brain; on rare occasions she keeps the dead person's memories and skills. Her brood replaces the muscle and sinew, and the colony rises up on the bones. Menacing more than ethereal | *As a player who wants to be seen as unsettling and dangerous, I choose this race so people sense something unnatural about me before they see the threat, and step aside when I pass.* Suits players who like a dark, horrifying look, being feared and never fully understood, and roleplay that leans sinister or tragic, including a character who may carry someone else's memories. |

Open questions:

- Which races can join which allegiances, and what is the in-world reason for each restriction?
- How did an elegant, nature-based race come to found a culture of conquest?
- Tytonar: who ran the Fulcrum experiments on owls, and when?
- Joj'Uk: which kingdoms' island nations are they native to, and how fully are they accepted in kingdom society?
- Worm-Borne: does a player character remember the life of the body it rose in, and how rare is that?
- Worm-Borne: how do the kingdoms treat them, given they infest the human lands, and which allegiances will accept them?
- Worm-Borne: are they connected to the demigod's corruption, or a separate horror from the old world?

## Core gameplay loop

Combat is the core of the loop, supported by exploring, gathering and crafting.

| Timescale | What the player does |
| --- | --- |
| 30 seconds | Fights, supported by exploring, gathering and crafting |
| 30 minutes | Clears a point of interest, finishes a quest or crafts an upgrade (examples) |
| 30 hours | Unlocks a new region, works toward a guild goal or masters a character build (examples) |

- **Failure:** a WoW-style ghost run. On death, the player returns as a ghost and runs back to their body to revive. Players keep their gear; death costs durability.

Open questions:

- How often does the player get something new (reward cadence)?
- How do we stop rivals camping a body in attack-on-sight PvP?

## Character systems

Characters have no classes. They progress by training skills, which raise the five stats and can also lower them, so every character is shaped by what they chose to train.

- **Skills:** players train specific skills. Earlier skills are prerequisites that unlock later ones, forming skill trees.
- **Training:** skills improve through quests. Trainers give skill quests, and the reward is progress in that skill. Trainer quests include non-combat challenges suited to the skill's stat, such as word or shape puzzles for Intellect skills; in the first version these challenges are required, at least at key milestones. Later, different trainers can teach the same skill through different approaches, so a player, or their alt, can take a different path to the same skill.
- **Origins:** at character creation, players pick a background or origin that gives some early skill progression. A soldier starts with some melee progression; a blacksmith's apprentice starts with some smithing and smelting. Worm-Borne players pick an origin like anyone else, but they also have the option of taking a random origin instead, echoing the memories and skills the queen sometimes keeps from the dead.
- **Stats:** skills are the only way to raise the five stats, and training can also lower one (see Stats).
- **Progression:** mainly horizontal. Base damage and mitigation scale, so progress mostly brings more tools and options rather than bigger numbers (see Playing together across progress gaps).

Open questions:

- Are stat challenges required throughout training, or only at milestones?
- Can players ever undo a path?
- How likely is a stat drop, and can a lowered stat be recovered?
- Creation: how much does appearance matter?
- What is the full list of origins, and how much progression does each give?
- Do origin skills also apply their stat gains and stat costs?
- Gear: how much of a character's power comes from items versus the character?
- Level cap and endgame: is there a ceiling, and what do players do once they reach it?

### Stats

Characters have five stats. Stats rise **only** by training skills, and training a skill also has a chance to lower a stat. A character's stats therefore record what they have trained, and every gain can carry a cost.

| Stat | Covers | Training challenge (examples) |
| --- | --- | --- |
| Constitution | What the body can take: health, stamina, resistance to poison, cold and Fulcrum corruption | Endurance: surviving harsh conditions, long treks, resisting poison or Fulcrum exposure |
| Intellect | Fulcrum magic, refining, artificery | Word and shape puzzles |
| Strength | What the body does: melee weapons, heavy armor, mining, smelting | Timing: forging at the right heat, a mining swing rhythm, hauling under weight limits |
| Agility | Archery, stealth, agility | Precision and reflexes: target shooting, obstacle courses, fine carving or stitching |
| Charisma | Bartering, persuasion, leading groups | Dialogue: persuading, bargaining or calming an NPC through conversation choices |

Each skill defines which stat it can lower, so costs follow the fiction, e.g. Fulcrum work taking a toll on the body.

Gathering and crafting jobs are skills like any other: training them raises stats and can lower them.

The skills below are an initial starter set, not the full skill tree.

### Combat skills

| Skill | Main stat | Can lower | Notes |
| --- | --- | --- | --- |
| Melee weapons | TBD | TBD | Swords, axes, spears, shields |
| Archery | TBD | TBD | One ranged option, not the centerpiece |
| Fulcrum magic | TBD | TBD | Consumes refined Fulcrum |
| Artificery | Intellect | Agility | Building and using Fulcrum devices in combat |

### Gathering skills

| Skill | Main stat | Can lower | Notes |
| --- | --- | --- | --- |
| Mining | Strength | Intellect | Includes Fulcrum ore. The Intellect cost keeps miners and refiners apart |
| Woodcutting | Agility | Charisma (provisional) | Felling trees; supplies woodworking |

### Crafting skills

| Skill | Main stat | Can lower | Notes |
| --- | --- | --- | --- |
| Smelting | Strength | Constitution | Metals only |
| Refining | Intellect | Constitution | Fulcrum only |
| Smithing, armor-making | Strength | Agility |  |
| Woodworking | Agility | Charisma | Shaping wood. Prerequisite for fletching, a planned advanced skill |
| Leatherworking | Constitution | Intellect |  |

### Utility skills

Utility skills are neutral: they raise no stat and carry no risk of lowering one.

| Skill | Notes |
| --- | --- |
| Cartography | Unlocks navigation help as it is trained, from light guidance up to full quest markers and waypoints |

Open questions:

- What are the main stat and cost for melee weapons, archery and Fulcrum magic?
- Future skills: herbalism (gathering), alchemy and tailoring (crafting), animal handling, trading, fletching (advanced woodworking), and the full skill trees.

## Combat

Combat is action-based: players aim, dodge and time attacks themselves, and the server checks every hit with lag compensation. Fast action combat over the internet is much harder than tab-target combat, so it shapes the network design.

- **Camera:** third-person, over the shoulder.
- **Weapons:** three combat styles: melee, ranged (archery is one option, not the centerpiece) and Fulcrum magic.
- **Group roles:** no traditional tank/healer/damage "holy trinity", since the game is skill-based. Each dungeon defines the mix of skills it needs, checked by its dungeon-finding tool.
- **Battle size:** large battles need caps or zone limits, since attack-on-sight PvP can draw big crowds.

Open questions:

- Is the third-person, over-the-shoulder camera confirmed?
- What is the largest fight size to support at launch?
- Are the Victorian council's early firearms part of ranged combat?
- How do enemies differ in behavior, not just in health and damage?

### Magic: Fulcrum

Magic comes from an ore called **Fulcrum**, the crystallized blood of the murdered mother goddess (see Lore). Players mine and refine it, then either consume it directly or use it to power devices.

- **Gathering:** Fulcrum has to be mined, so deposits are valuable territory and likely PvP hotspots.
- **Refining:** raw ore is processed before use.
- **Consumed:** using Fulcrum spends it. This creates steady demand and a natural economy sink.
- **Devices:** Fulcrum powers items and machines, built through Artificery.

Open questions:

- Who can refine Fulcrum, and does refining quality matter?
- What kinds of devices exist, and how do they differ by kingdom?
- Does using Fulcrum carry a cost or risk?

## Exploration & open-world structure

The world is one continent, as seamless as possible, using loading tricks like World of Warcraft's to hide transitions. Moving through it should be fun, and finding things should be rewarding.

- **Layout:** each kingdom lands on its own shore. Merchants choose which shore to start on when they create a character. Each kingdom has a port city on its coast and at least one major frontier city further inland. The interior beyond is unclaimed.
- **Gating:** none. Players can go anywhere from the start, even straight to the center, if they're willing to die. Danger, corruption and Fulcrum generally rise toward the center of the continent, where the demigod sleeps, with dangerous and safe pockets breaking the pattern in both directions.
- **Traversal:** on foot and by mount. Fast travel exists only between cities, and it is very limited and expensive, so journeys stay dangerous and trade routes matter.
- **Points of interest:** ruins of the old civilization (dungeons, lore, clues to the demigod), contested Fulcrum deposits, corrupted native camps and lairs, and natural wonders with rare resources.
- **Settlements:** smaller towns are scattered between the cities so players can craft in the field without managing buildings. Some belong to an allegiance; others are neutral. Neutral settlements include friendly native villages and merchant caravans; every faction can use them, and merchant players get special discounts there. There is no claimable land or player building.
- **Guidance:** players choose their own level of guidance through the Cartography skill. Without it, guidance is light: directions in words and landmarks. The more a player trains Cartography, the more guidance they get, up to full WoW-style markers and waypoints.
- **Dynamic world:** mostly static. Resource nodes and monsters respawn over time. The landscape changes only through the overarching narrative: when the player base completes certain server-wide objectives, the world changes permanently.

Open questions:

- What limits fast travel (cost, cooldown, no cargo)?
- Do boats, climbing or gliding exist?
- How dense are points of interest?
- What server-wide objectives change the world, and how?

## Quests & narrative

The player base slowly uncovers the truth about the sleeping demigod and what happened to the old civilization. This is a shared, server-wide mystery rather than one player's personal story. Lore is decentralized: the focus is on many smaller stories, and no player is cast as the savior.

- **Quest types:** trainer quests drive all skill progression, so they are the largest and most varied quest type. Every skill tier needs quests, which is a lot of content; reusable quest templates and repeatable quests help.

Open questions:

- What wakes the demigod, and can players speed it up or delay it?
- Can choices change the world, and for whom (just the player, or everyone)?
- What other quest types exist: hand-crafted story quests, procedural quests, world events?
- How is the story told: cutscenes, dialogue, environmental storytelling, item lore?
- Are there companions or NPC relationships?

## Economy, crafting & loot

A multiplayer economy needs a balance of sources (where gold and items come from) and sinks (where they leave), or inflation breaks it within months. ArrowHead's economy is player-driven and regional.

- **Loot:** crafters supply solid everyday gear, while rare and unique items drop from ruins, dungeons and powerful corrupted creatures. All gear, including dropped epics, can be upgraded and enhanced by crafters, so every item feeds the crafting economy.
- **Crafting:** a full role players specialize in. Crafting skills follow the stat rules, so specialization pushes players to trade with each other (see Character systems).
- **Gathering:** Fulcrum ore is the key resource, since it drives all magic.
- **Trading:** regional auction houses only. Only certain cities and settlements have one, and each holds only the goods listed at that location. There is no global market, so prices differ by place and goods must be carried between markets. Players can also trade directly.
- **Repairs:** durability loss on death drives repairs. NPCs repair for a fee; player crafters repair using materials instead of currency, which is much cheaper for the customer, keeps repairs a sink, and keeps demand up for gatherers.
- **Sinks:** repairs, Fulcrum consumed by magic, upgrades and enhancements, fast travel, guild hall rent, and the merchant guild registration fee.
- **Currency:** one shared currency for everyone, in gold, silver and copper. Kept simple on purpose, with no lore explanation needed.

Open questions:

- What resources exist besides Fulcrum, and where are they found?

## Social & multiplayer systems

The game is a shared world with open faction PvP, so social systems are core. The rules below keep PvP fair for newer players while letting rivals talk, trade and even share a guild.

- **Dungeons and grouping:** dungeons range from solo dungeons to group dungeons of 3–5 players. Each dungeon comes with a dungeon-finding tool: because there are no classes, it checks whether a party has the right mix of skills for that dungeon to be fair, rather than filling fixed role slots. There are no raids in the first version; raids may be added later if the game succeeds.
- **Guilds:** every guild registers with one allegiance. A guild registered with the merchants can include members from any allegiance, but pays a recurring fee (e.g. monthly gold), which doubles as an economy sink. Members can't attack their own guildmates, though rival kingdoms' NPCs and other players still treat them as enemies. Guilds get a shared bank, a rented guild hall in a city or settlement, guild contracts with group rewards, and an identity (name, crest on gear, reputation with the allegiance).
- **Dueling:** a dueling flag allows consensual, friendly PvP between any players.
- **PvP:** open PvP is a server setting, and official servers come in PvP and PvE-only versions.
    - On PvP servers, rival allegiances attack on sight, NPCs included. Neutral players are exempt in cities. Starting zones have more NPC guards to deal with groups of veteran players invading.
    - On PvE-only servers, players can't fight each other, but rival kingdoms' NPCs and guards still attack, so merchants keep their safe-access advantage.
    - In player-vs-player fights, everyone's damage output and damage mitigation are normalized. A newer player deals about the same damage to a veteran as the veteran deals to them; the veteran's edge is having more abilities and tools. This does not apply against monsters, where higher-level creatures stay harder to hit. Gear adds a limited edge, such as special effects and enhancements, rather than raw damage.
- **Communication:** proximity chat (players nearby) and regional chat, with no allegiance restriction: players from rival kingdoms can talk to each other.
- **Solo players:** the open world, trainer quests and most of the story can be done solo; the hardest dungeons and the deepest ruins need a group. Server-wide story progress is not tied to guilds: an unguilded player has just as much impact as a guilded one.

Open questions:

- Where can the guild bank be reached?
- Does proximity chat include voice?
- Do guild and party chat channels exist?

### Playing together across progress gaps

Friends with very different amounts of play time can always group together. This matters most for the target audience: players with a couple of hours a week whose friends play much more.

- **The group leader sets the level:** every group has a leader. Content is scaled and gated to the leader's level, and every member's base damage output and mitigation are scaled to match. A veteran following a newer friend plays at the friend's level; a newer player following a veteran is raised to the veteran's level.
- **Progression gives tools, not requirements:** because base damage and mitigation scale, a character's progress shows up mainly as more abilities and options, not as numbers that lock others out. This matches PvP normalization and pillar 2.

Open questions:

- How is a character's level measured, given there is no single character level (e.g. total stat points or the tiers of skills trained)?
- How do rewards work when a veteran plays at a newer friend's level, so neither feels their time is wasted?

## Technical direction

ArrowHead uses a custom dedicated server written in Go, with a game engine used only for the client. The server is light, fully controlled, and easy for customers to host and mod.

- **Client engine:** Godot, .NET version (C#). Its MIT license can't change under a new owner, and C# carries over from Unity experience. The client is thin: it holds no game rules beyond prediction, so it stays replaceable.
- **Server language:** Go, partly as a chance to learn it, and because a separate language enforces a clean split between client and server code.
- **Shared definitions:** since no code is shared, network messages, skills, items and quests live in language-neutral schema and data files that both sides read or generate code from. Client-side prediction of movement and combat is written twice, kept small, and checked against the server.
- **Networking model:** client–server and server-authoritative. Dedicated servers start with smaller populations, built so they can later scale into a sharded MMO backend. The seamless world needs the server to split the map into regions behind the scenes and hand players between them without visible loading.
- **Designed in from the start:** a server light enough for customers to self-host, and mod support (custom content, quests, items and rules).
- **Platform:** PC only.

Open questions:

- Persistence: what is saved, where, and how often?

### Server architecture: simulation vs. scaling

The same game simulation runs in two builds. The public, self-hosted server is capped at about 10–15 players; the company-run official servers scale much higher. The game rules live in one simulation core, and everything about scale sits behind interfaces with two implementations.

| Concern | Self-hosted build (public) | Official build (company-run) |
| --- | --- | --- |
| World partition | One process simulates the whole map | The map is split into regions, each run by its own process |
| Crossing region borders | Not needed | Players are handed between region processes; entities near a border are mirrored to the neighbor so the world feels seamless |
| Storage | A local file database (e.g. SQLite) | A database cluster |
| Chat, markets, guilds | In-memory, inside the one process | Shared services connected by a message bus |
| Login and routing | Built in | A gateway that routes players to the right region |
| Player cap | About 10–15 | Much higher |

The simulation core only talks to these interfaces, never to a specific implementation, so game code and mods behave the same in both builds.

**Enforcing the cap:** a setting alone can be modded away, since full modding is assumed. The real limit is architectural: the public build has only the single-process implementation, so it cannot grow far no matter what is changed.

Open questions (after the prototype):

- Does the server scaling layer stay closed-source?
- Should the license limit commercial hosting of public servers?

## Business model & production

ArrowHead is a personal project for now: a solid prototype with a limited amount of content comes first, then possibly a pitch for funding. Programming and art are done in-house; audio and music will be outsourced.

- **Revenue:** mainly the upfront purchase and expansions.
- **What customers get:** both the game client and the server software, so anyone can host their own server. Playing on the official shared servers requires a subscription. Nothing sold gives a gameplay advantage.
- **Official vs. self-hosted servers:** fully separate; characters cannot move between them.
- **Modding:** full modding of self-hosted servers is assumed, since the server software ships to everyone. Mod support is designed in from the start so it is easier to support.

Open questions:

- What is the price of the base purchase?

### Prototype scope

The prototype proves what makes ArrowHead different, with a limited amount of content.

| Include | Why |
| --- | --- |
| One small settlement with trainers and crafting, plus a surrounding wilderness area for combat | Shows training, crafting and the world, without the art and time a full city needs |
| Action combat against a few corrupted creatures | The core loop has to be fun |
| The stat system: 2–3 skills with stat gains and the risk of losing stats | Pillar 2, the system that sets ArrowHead apart |
| One gather-to-craft chain, e.g. mining → smelting → smithing | Shows the player economy |
| One trainer quest with a stat challenge, e.g. an Intellect puzzle | The non-combat training |
| Client–server multiplayer with a few players | Proves the technical foundation |

Left for later: the other kingdoms, PvP, guilds, dungeons, regional markets, and most of the lore.

### Milestones

Dates are open for now.

| Milestone | Done when | Built by |
| --- | --- | --- |
| 1. Prototype | Everything in Prototype scope works with a few players on the single-process Go server | Solo |
| 2. Pitch | The prototype is polished enough to show: a small settlement with trainers and crafting, and a wilderness area for combat, plus this doc and a short pitch deck | Solo, with outsourced audio |
| 3. Vertical slice | One kingdom's full shore at near-final quality: port city, more skills, a dungeon, regional markets | Funded team |
| 4. Alpha | All three kingdoms and the merchants, PvP and PvE servers, guilds, the self-hosted server build | Team |
| 5. Early access | Official servers running, with the scaling layer built | Team |
| 6. Launch | Full release, followed by expansions | Team |

### Top risks

Ordered by how likely each is to sink the project.

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Solo scope and burnout | One person handles design, programming and art for an MMO-shaped game | Keep the prototype to its listed scope; build only the single-process server first; buy or license assets where it saves time |
| Quest content volume | Every skill tier needs trainer quests, and each needs a stat challenge | Reusable quest and challenge templates; data-driven content; a small starter skill set |
| Stat loss feels punishing | Losing a stat from training can feel unfair rather than like a choice | Each skill shows its cost clearly; test it in the prototype before building more skills |
| Open PvP drives away the target audience | Players with two hours a week may quit after being ganked | Open PvP is a server setting, and official servers come in PvP and PvE-only versions; PvP servers add normalization and starting-zone guards |
| Action combat over the network | Hit detection and lag compensation are hard, especially with a separate client and server language | Prove combat in the prototype first; keep predicted logic small |
| Cheating, since the server ships | Anyone can study the server code for exploits on official servers | Server-authoritative design; extra protection on official servers; scaling layer decided after the prototype |
| Seamless world across regions | Handing players between region servers without visible seams is complex | Not needed for the prototype or self-hosting; build it later, possibly with funding |
| Players split across servers | Self-hosting may thin out the official servers' population | Official servers offer the large shared world; revenue relies on purchases and expansions, not subscriptions |
| Learning Go during development | Slower early progress and possible rework | Start with small, self-contained server pieces; refactor once comfortable |

## Idea parking lot

Ideas that don't fit a section yet. Open questions live in their own sections.

- The Vidari's ritual tattoos could record a character's life: new markings appear as they train skills or reach milestones.
- Cartography could let players chart and sell maps, which suits the merchants.
- Neutral merchants could become the natural traders, couriers and diplomats between rival kingdoms.
