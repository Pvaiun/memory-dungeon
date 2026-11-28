# Primer

The least you need to know to work on the game. Read it first. Everything else is reference: open the section the work needs (the map at the end says where), not the whole document. It describes; it doesn't decide. The detailed documents win where they differ, and each opens with **The director's rulings** on its subject, which win over the rest of its page, and no number is given here: numbers live in the data.

## What this is

- **The game** is a party-based JRPG dungeon crawler with automatic combat, played on a phone-sized browser interface.
- **The core set is the game's content:** the combat rules, 16 classes, gear, formations, upgrades and mythics, 29 enemies, and the **rogue mode**, which is the game. Free play keeps everything available as a sandbox.
- **The repo designs it:** a schema, a headless engine, simulations and the interface. Everything is built and approved, and tuned by simulation for a first playtest.

## How it plays

- **Preparation is the game.** There's no control during fights. The player chooses who fights, what each one wears, where each one sits and the order of their abilities, then watches. The player can read every enemy's stats, passives and actions before a fight and in the bestiary, and learns the rest by watching, from fights told mostly in text and numbers, in the style of Game Boy-era JRPGs.
- **A rogue run** is three acts, each a map of 12 floors on Slay the Spire's structure. The rooms are fights, elites, events, shops, chests and campfires, with a boss at the top, shown from the start.
  - **The party** is three units around a leader, with a bench at camp that grows from two seats to four.
  - **What carries:** HP, MP, knockouts and ability cooldowns carry from fight to fight; statuses don't.
  - **Losing:** a lost fight ends the run, unless the player spends a Destiny Shard (act I's and act II's bosses give one each) to go back to the moment the fight's preview opened, with everything as it was then, and prepare again.
  - **Rewards:** wins pay gear, formations, recruits, training, supplies and gold.
  - *Core set: the rogue mode* has the details.

## Units

- **A class is a unit.** A party holds at most one of each class. Units don't level up. Gear, formations and training make them stronger.
- **A class has** stats on a scale of 1 to 5, a passive only it has, three abilities, and the kinds of gear it can wear. It has a trunk (its base kit) and three identities a run can build it toward, each with versions, a weapon kind and loot that lean to it. In the rogue mode a unit starts knowing some of its abilities, at random, and learns the rest by training.

| Class | Role | Class | Role |
| --- | --- | --- | --- |
| Knight (starter) | Protector | Monk | Sunders with a blur of blows |
| Cleric (starter) | Healer | Assassin | Burst killer |
| Ranger (starter) | The marksman | Vampire | Drains to outlast |
| Bramble knight | Thorns tank | Pyromancer | The glass cannon of long casts |
| Hoplite | The bruiser | Frostweaver | The ice wall that shatters |
| Paladin | The judge | Stormcaller | The striker among the mages |
| Valkyrie | The shieldmaiden | Geomancer | Hits hardest behind stone |
| Bard | Party tempo | Hexer | The spellblade |

## A fight

- **Time.** A fight runs in real time, counted in ticks, and nobody gives orders. Every action (a basic attack or an ability) has a wind-up, a cooldown and a recovery. Basic attacks never wind up. A free unit uses its first ready ability in the order it was slotted, otherwise its basic attack. An ability is ready when it's off cooldown, its condition holds and the unit has the MP. Past a set time, an enrage makes everyone hit harder, so no fight stalls.
- **MP is fuel.** No class regains MP in a fight by itself. Regen comes only from gear and a formation seat, plus a few abilities and statuses. Builds differ in whether they spend HP or MP.
- **One kind of hit.**
  - **Every hit** can be dodged (Evasion) and is cut by Defense.
  - **A status's own damage** (Burn, Bleed, Shock…) is untyped: Evasion and Defense never meet it.

  There are no elements as mechanics: fire, ice and the rest are themes only. Every amount says what stat it scales from; nothing scales by default.
- **Targeting.** Foes pick party members at random, weighted by **draw**, which comes from Aggro. Every 25 Aggro doubles a party member's draw, so a unit built to draw fire takes most of the picks. The party picks foes on a gentler curve.
  - **Taunt** forces foes' first pick.
  - **Hidden** can't be picked.
  - **Seek** gets past Taunt.
  - **Area** hits everyone.

  An ability can name its own target with a fixed phrase ("the ally with the lowest share of max HP").
- **Statuses.** Everything that happens on an event or a timer is a status (27 of them), and there are 10 special stats (the three speed stats among them) and 6 effects. A status does the same thing whoever applies it: the applier sets only how many stacks it adds. Its length is its own, with one exception: bosses resist repeated Stun, Silence and Slow. The families:
  - **The staples:** Regen, Shield, Might, Weaken, Guard, Stun, Slow, Haste, Taunt, Bleed.
  - **Built up over a fight, and draining away:** Burn, Chill (it shatters at its cap), Shock, Sunder. With Bleed, these five are the **afflictions**.
  - **The rest:** Marked, Silence, Hidden, Rot, Clarity, Aegis, Bewildered (a foe's next swing on its own side), Brittle (the next hit taken crits), Blur (the next hit taken misses), Fixated (a foe's picks held on one unit), Owed (hits that wait and land at once), and Doom and Bulwark, which only enemies use.
- **Tiers** say how widely a piece appears. A Fundamental is in many classes and the first fights, and a Specialist in a few. Nothing is locked to one class: what one class uses today can appear on other classes, gear and formations. Doom and Bulwark are a tier of their own, enemy-only.

## Gear, formations and training

- **Gear has four slots:** weapon, armor, offhand and amulet. Slots have no job, and only weapons carry behaviour of their own.
  - **Weapons:** twelve kinds, each a speed, one or two hands and three words: how hard it swings per tick, how much of that is the wearer's Attack, and how many stats its pieces carry. A kind pays for a heavy swing in stats, or the other way round. The kind sets the unit's basic attack, and the interface shows its damage per tick. A two-hander (bow, great weapon, staff) leaves the offhand empty.
  - **Who wears what:** each class wears three weapon kinds (one at least one-handed), one or two of the four armor types and three of the thirteen offhand kinds, picked by its fantasy. A kind has three to five wearers, so a class's loot is partly its own. The amulet fits everyone.
- **Rarity is specificity,** and above rare strangeness, not power.
  - **Common:** stats.
  - **Uncommon:** a simple effect.
  - **Rare:** a designed effect, often conditional on a set-up the party makes, sometimes exotic (no build's).
  - **Legendary:** bends a rule; often exotic. It carries a rare's stats.
  - **Mythic:** takes one thing its class does to an extreme. Each class has one, and a unit wears one at most.

  Every piece carries stats at every rarity, and each piece's stats are its own, not its kind's. There are 324 pieces, 16 mythics and a plain weapon of each kind. Every piece is fixed, with no random affixes. A card says what the piece does and who can wear it, never what it's for, and nothing shows a player which build to make.
- **A formation** is three seats and maybe a party effect: a shape and a rhythm (who is struck, who acts often, who hits hard, who waits). A seat changes the stats of whoever sits in it, or gives it statuses. There's no battlefield geometry: Aggro on the seats is what makes a front line. A run starts with Neutral (three empty seats), and there are 35 more: common, rare and legendary.
- **Training** is learning an ability, or taking an ability's or passive's power step, or one of its two versions (A or B). Every ability and passive has a power step and two versions: 64 upgrades in all.
- **Colours.** The web is sorted by five colours, on the model of Magic's colour pie. Each is a temperament: what it never does, the mechanics it prefers, a profile on four ways to win (burst, build up, debuff or disable, sustain) and a style in each. A class is a commander of one colour or several. The colours themselves aren't designed yet (*The colours*).
- **Builds.** Today's loot was made from nine builds; they aren't the poles of new work. A build is a way to play you can watch: someone watching can tell which build is playing and what it's waiting for. There are nine, as roads, with doors where a run drifts from one to the next, and engines: small synergies designed in advance for a player to find (*Gear design: the builds*). Builds are found, not picked: only about a third of a build's pieces name its keyword, and the rest sit on its other threads. The gear design isn't finished: its philosophy is in `docs/gear-design/`.
  - **Landslide:** two load, one strikes: a long quiet, then one huge blow.
  - **Thousand Cuts:** a wound opened, then cashed by a dense stream of small hits.
  - **Bonfire:** a fire that dies unless the party keeps feeding it.
  - **Cold Snap:** frost that builds until it breaks, on a beat you can count.
  - **The Storm:** a charge on the field that makes every foe's own action cost it.
  - **The Hunt:** three on one marked foe, then a staircase of kills.
  - **The Toll:** one is struck, two profit; foes hurt themselves on the anchor.
  - **Barrage:** two serve one caster, who fires in salvos.
  - **Blood Pact:** one pays in life, one drinks, one gives.

## Enemies

- **Enemies use the class rules:** the same stats, statuses and target phrases.
- **Ranks:** minion, elite and boss. Every foe carries some Defense, more by rank. A boss has a signature move or gimmick, and resists repeated control.
- **Each enemy is built on a challenge,** a puzzle that a party answers with the strengths in its own kit. Raw power can partly make up for a missing strength.
- **Fights:** at most 8 foes. Some enemies summon more, and nobody leaves a fight alive.
- **Regions:** the 29 enemies live in seven regions, and each act is one of them. Act I is the Old Road. Act II is the Crypt, the Fire Mine or the Ice Pass. Act III is the Storm Tower, the Deep Crypt or the Tower Top.

## Numbers

- **The documents give words,** never numbers: stats from 1 to 5, quick, short or long cooldowns, a few, several or many stacks.
- **The data turns each word into a number,** in one place: `content/core-set/scale.ts`.
  - **Amounts** are stored at 1,000 a point (HP 2 is 2,000), and the interface divides them back down.
  - **Percentages** stay in percent.
- **Every value is tuned by simulation, and none is final:** the playtest judges. Tune by changing a constant and running `npm run content`. Don't copy numbers into the documents: name the constant instead.

## Words used in this repo

- **Seat:** a formation slot.
- **Bench:** the members at camp.
- **Trio:** a party of three.
- **Rungs:** a build's three levels, from what most runs find to its most specific pieces.
- **Route:** a set of classes that carries a build.
- **Road, door, engine:** a build; where a run drifts from one build to the next; a found synergy designed in advance (*Gear design: the builds*).
- **Knob:** a fight's difficulty, as a percentage more foe HP and damage.
- **Heat:** the difficulty levels opened by won runs.
- **Pack:** the generated `content/core-set.pack.json` that the engine reads.

## Where to look

| To work on | Read |
| --- | --- |
| The director's standing direction on a subject | The director's rulings, the first section of that subject's document below |
| How a fight runs: timing, targeting phrases, the damage order | `docs/core-set/combat.md` |
| What each status, special stat and effect does; how statuses stack and end; the tiers | `docs/core-set/vocabulary.md` |
| Weapon kinds, who wears what, and what a formation is, as rules | `docs/core-set/gear.md` |
| A class's design: its plan, kit, tests, and which parties beat what | `docs/core-set/classes.md`; its numbers in `content/core-set/classes.ts` |
| An enemy's design, and the list of challenges | `docs/core-set/enemies.md`; numbers in `content/core-set/enemies.ts`; free play's encounters and dungeons in `dungeons.ts`; their test trios in `tests.ts` |
| How a run works | `docs/core-set/rogue-mode.md`; numbers in `content/core-set/rogue.ts` and `rogue-knobs.json` |
| Designing or changing gear, formations, upgrades or mythics | `docs/gear-design/philosophy.md` first: the director's intent, rhythm, what makes a piece good, and how loot is made |
| How the web is sorted: the colours, the ways to win, what checks a wheel, and the order of work | `docs/colours.md` |
| The nine builds today's loot was made from: rhythm, threads, routes, rungs, needs, and the doors between them | `docs/gear-design/builds.md`; the build test's parties in `tools/build-parties.ts` |
| The engines: each found synergy, what combines and what the player sees | `docs/gear-design/engines.md` |
| What each build should look like in a fight, for reading or checking one; the standing targets for a fight's shape | `docs/build-cards.md`; the bands in `tools/balance/sheet.ts` (`BANDS`); the feel reader's brief in `docs/feel-reader.md` |
| The loot's rules: each rarity, the stock, writing pieces, formations, upgrades, mythics, levers held back | `docs/gear-design/loot.md`; each item and its card text in `content/core-set/pieces/`, `formations.ts` and `upgrades/`, or as one line each from `npx tsx tools/loot-list.ts` |
| Any number | `content/core-set/scale.ts` |
| What content can express | `PRIMITIVES.md` (generated from `src/schema.ts`) |
| The interface | `ui/README.md` |
| The code: what each file is, and where to start | `docs/code-map.md` |
| Balance and tuning: the director's rulings, the measuring tools, what to watch | `docs/balance.md` |
| What's built and waiting on the director, and the open questions | `docs/open.md` |
