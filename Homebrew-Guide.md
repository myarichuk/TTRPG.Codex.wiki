# Homebrew Guide

Everything in TTRPG.Codex that a game needs (the classes, spells, monsters, items, even the rules of the
character sheet) is **data**. You can add your own without writing any code. This guide walks you from "I
want one custom monster" to "I want my own game system".

| I want to… | Use | Effort |
|---|---|---|
| Add a monster, item, spell or feat to **one campaign** | [The Library editor](#1-quick-homebrew-in-the-library) | Minutes, no files |
| Reuse my creations across campaigns, or share them | [A content pack](#2-your-own-content-pack) | A few small text files |
| Add lore or flavour text to existing entries | [A flavour overlay](#3-flavour-text-for-existing-entries) | One file |
| Play a different game altogether | [Your own system](#4-your-own-game-system) | An evening |

> **Playing it safe with other people's work.** Only add material you made yourself or that is licensed so
> you may use it. Every pack declares its licence, and the app shows it under every entry and on the
> **About & licences** page. Do not copy rules text from books you do not have the right to reuse.

---

## 1. Quick homebrew in the Library

This is the fastest way, and it needs no files. It is for the DM, inside a campaign.

1. Open **Library** and press **New homebrew**.

   ![The homebrew editor](images/app-homebrew-editor.png)

2. Choose a **Type** (creature, spell, magic item, equipment, feat, class, and so on), give it a **Name**
   and a **Description**. The description understands `**bold**`, `*italic*`, `- ` bullets and `| tables |`.
3. Fill in the fields that appear for that type (a creature gets hit points, armor class and ability
   scores; a spell gets level, school and components; and so on). Add **Tags** if you like. Every type also
   has a **Lore** group for flavour text.
4. **Save.** It appears in the Library next to the built-in content, marked as homebrew, and your players
   can see it.

Handy things from there:

- **Homebrew copy** on any entry starts a variant with all its fields filled in. Best way to make "an
  orc, but meaner".
- **Add to cast** on a creature makes a copy you can use at the table.
- **Edit** changes a homebrew entry later.
- **Export pack** (top of the Library) downloads **this campaign's homebrew** as a content pack file. Put
  it in your [My content folder](#where-your-files-go) and the entries are available in every campaign.
- **Import from another campaign** copies homebrew from a campaign you also run on the same system.

---

## 2. Your own content pack

A **content pack** is a folder of small text files (YAML) that adds entries to a system. Packs are how
the Fifth Edition SRD itself is built, so yours work exactly like the built-in ones.

### Where your files go

The launcher has a folder for your own content that is **never touched by updates**. Press **My content**
in the [launcher](The-Launcher), or find it yourself:

| System | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\TTRPG.Codex\content` |
| macOS | `~/Library/Application Support/TTRPG.Codex/content` |
| Linux | `~/.local/share/ttrpg-codex/content` |

(Do not put your files inside the application's own `content` folder: an update replaces it.)

### A pack in five minutes

Let's make **Ember Coast Extras**: a monster, a magic item and a lore page for a smugglers' coast. Make
this folder inside **My content**:

```
ember-coast-extras/
  manifest.yaml
  monsters/
    ember-hound.yaml
  magic-items/
    lantern-of-the-tide.yaml
  lore/
    the-ember-coast.yaml
```

**`manifest.yaml`** says what the pack is and which system it is for:

```yaml
id: ember-coast-extras      # unique, lower-case, never changes
name: Ember Coast Extras    # what people see
version: 1.0.0
systemId: srd5e             # the system these entries are for
kind: homebrew              # rules | world | homebrew
dependencies:
  - srd-5.2.1               # loaded first, so entries can build on it
description: A few creatures, treasures and tales for a smugglers' coast.
authors:
  - Your Name
license:                    # shown under every entry; say what others may do with it
  name: CC0-1.0
  url: https://creativecommons.org/publicdomain/zero/1.0/
  attribution: Released to the public domain by its author.
```

**`monsters/ember-hound.yaml`** is one creature. Its `properties` are the creature fields:

```yaml
id: ember-hound
type: monster
name: Ember Hound
description: >-
  *Medium Elemental, Unaligned*


  Smugglers keep these glowing hounds to sniff out the coastguard.
tags: [elemental, coast]
properties:
  size: Medium
  creatureType: elemental
  alignment: unaligned
  armorClass: 13
  hitPoints: 27
  hitDice: 5d8 + 5
  speed: 40 ft.
  strength: 12
  dexterity: 14
  constitution: 13
  intelligence: 3
  wisdom: 12
  charisma: 6
  challengeRating: 1
  xp: 200
  senses: darkvision 60 ft., passive perception 13
  immunities: [fire]
  traits:
    - name: Smoulder
      description: A creature that touches the hound or hits it with a melee attack takes 2 (1d4) Fire damage.
  actions:
    - name: Bite
      description: 'Melee Attack Roll: +4, reach 5 ft. Hit: 7 (1d8 + 3) Piercing damage plus 3 (1d6) Fire damage.'
```

**`magic-items/lantern-of-the-tide.yaml`:**

```yaml
id: lantern-of-the-tide
type: magic-item
name: Lantern of the Tide
description: >-
  Wondrous Item


  A brass lantern that burns with cold blue light. While it is lit, you can breathe underwater and
  the light reaches 30 feet, even through the deepest water.
tags: [rare, wondrous]
properties:
  category: Wondrous Item
  rarity: Rare
  attunement: true
  flavor: The harbourmaster swears it was fished out of a net, still lit.
```

**`lore/the-ember-coast.yaml`:**

```yaml
id: the-ember-coast
type: lore
name: The Ember Coast
description: >-
  Cliffs of red rock, hidden coves and a lighthouse nobody admits to keeping.
```

### Load it

Packs are read when the server starts, so in the launcher press **Stop server**, then **Start server**.

Check it worked:

- In your campaign, open **Settings → Content packs**. **Ember Coast Extras** is in the list.

  ![Content packs in the campaign settings](images/app-settings-packs.png)

- Open the **Library** and search for "ember". The hound is there, and **Add to cast** works.

  ![The Ember Hound in the Library](images/app-library-pack-entry.png)

- If something is wrong, open **About & licences**: problems are listed under **Content warnings**, and
  the **Log** in the launcher has the details (look for "was skipped").

  ![The About page](images/app-about.png)

### Turn a pack off for one campaign

**Settings → Content packs** lists every pack. Untick one to keep it out of that campaign's Library, then
**Save pack selection**. With nothing ticked, every pack is in play.

### Share a pack

Zip the pack's folder (so `manifest.yaml` is at the top of the zip) and rename it to end in `.zip` or
`.cdx`. A friend drops that single file into their **My content** folder and restarts the server. A pack
file is a complete, self-contained thing, so include your licence in the manifest.

### What each type can hold

The fields are defined by the **system**. For the Fifth Edition SRD, the commonly used ones are:

| Type (`type:`) | Folder | Useful `properties` |
|---|---|---|
| `monster` | `monsters/` | size, creatureType, alignment, armorClass, hitPoints, hitDice, speed, strength … charisma, challengeRating, xp, senses, languages, skills, savingThrows, resistances, immunities, vulnerabilities, traits, actions, bonusActions, reactions, legendaryActions |
| `spell` | `spells/` | level, school, castingTime, range, components, material, duration, concentration, ritual, classes, damageType, higherLevel |
| `magic-item` | `magic-items/` | category, rarity, attunement, armorClassBonus |
| `equipment` | `equipment/` | category, cost, weight, damage, properties, armorType, armorBase, armorDexCap, armorClassBonus, strength, stealth |
| `feat`, `class`, `subclass`, `species`, `background` | their own folders | see the SRD pack for examples |
| `lore`, `rule`, `condition` | `lore/`, `rules/`, `conditions/` | category and text |

The complete list, with every field and its type, is the `entityTypes:` section of
[`content/systems/srd5e/system.yaml`](https://github.com/myarichuk/TTRPG.Codex/blob/main/content/systems/srd5e/system.yaml).
The built-in SRD entries in `content/systems/srd5e/packs/srd-5.2.1/` are good examples to copy from.

A single file may hold one entry (as above) or a list of entries (start each with `- id:`).

### Common mistakes

- **Tabs instead of spaces.** YAML only allows spaces. Indent with two.
- **A colon inside a value.** Put the value in quotes: `description: 'Hit: 7 damage'`.
- **An `id` that clashes.** Two entries of the same type must not share an `id`. If another pack has the
  same one, the pack with the higher `priority:` in its manifest wins.
- **Wrong `systemId`.** It must match a loaded system exactly (`srd5e`, `simple-d6`, or yours).
- **A `dependencies:` name that does not exist.** It must be another pack's `id`.
- **Forgetting to restart.** Packs load when the server starts.

---

## 3. Flavour text for existing entries

You can add a quote or a bit of lore to entries **someone else's pack defines** without copying them. Make
a pack that depends on that one and put lists under `flavor/<type>/`:

```yaml
# flavor/spell/my-lore.yaml
- id: fireball                 # the spell's id in its own pack
  flavor: >-
    The first fireball was an accident in a bakery. Nobody talks about the bakery.
```

Only the four lore keys (`flavor`, `habitat`, `behavior`, `imagePrompt`) are accepted, so flavour can add
colour but never change a rule. The SRD's own flavour text is made this way
(`content/systems/srd5e/packs/codex-flavor`).

---

## 4. Your own game system

A **system** defines what a character is: its attributes, resources (such as hit points), sheet fields,
which kinds of entries exist (spell, monster, item…), and optionally the rules that check a sheet. The
shipped **Simple d6** is a complete, tiny example.

1. Copy
   [`content/examples/simple-d6`](https://github.com/myarichuk/TTRPG.Codex/tree/main/content/examples/simple-d6)
   into your **My content** folder and rename it.
2. In `system.yaml`, change the `id`, `name` and `description` (the `id` is permanent: campaigns refer to
   it).
3. Edit the `attributes`, `resources` and `actorFields` to describe your characters, and `entityTypes`
   to describe the content types you want (each with its fields).
4. Put content in a pack next to it, with the manifest's `systemId` set to your new `id`.
5. Restart the server. Your system appears in the **Game system** list when you create a campaign.

A minimal system looks like this:

```yaml
id: my-game
name: My Game
version: 1.0.0
description: A tiny game of my own.
attributes:
  - { key: might,  label: Might,  abbreviation: MIT, default: 3, min: 1, max: 6, modifier: none }
  - { key: wits,   label: Wits,   abbreviation: WIT, default: 3, min: 1, max: 6, modifier: none }
resources:
  - { key: HP, label: Hit Points, maxKey: HP_Max, default: 10, isPrimary: true }
actorFields:
  - { key: level, label: Level, type: Number, defaultValue: 1 }
dice: { initiative: 1d6, check: 1d6 }
entityTypes:
  - type: item
    label: Item
    pluralLabel: Items
    folder: items
    icon: package
    fields:
      - { key: weight, label: Weight, type: Number }
```

Field types are `Text`, `LongText`, `Number`, `Boolean`, `Dropdown`, `TagList`, `EntityReference`,
`Collection` and `ImagePicker`.

Character-sheet rules (point buy, spell lists, hit points from hit dice, armor class, multiclassing and
more) are all optional and are described in the complete reference:
**[Systems and content packs](https://github.com/myarichuk/TTRPG.Codex/blob/main/docs/CONTENT_PACKS.md)**.
A broken `system.yaml` does not stop the app: it is skipped, and the problem is shown under **Content
warnings** on the About page.

### Even further

For behaviour that data cannot express (custom dice, special systems), a developer can write a compiled
plugin: a `.dll` placed in the content folder. That is for programmers; see the reference above and the
source.

---

## Tips

- **Start small.** One monster first. Add the manifest, restart, check it loads, then grow.
- **Copy an SRD entry** and change it. The files in `content/systems/srd5e/packs/srd-5.2.1/` are tidy
  examples of every type.
- **Keep a backup of your content folder.** It is the only copy of your homebrew outside your campaigns.
- **Tell people your licence.** Put it in the manifest: it travels with the pack.
