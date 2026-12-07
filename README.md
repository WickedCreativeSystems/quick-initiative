# Quick Initiative

A light initiative tracker for Obsidian. The whole fight lives as plain text in your note, so it syncs, survives restarts, and still reads fine if you ever uninstall the plugin.

![Quick Initiative tracking a fight inside a note, with the note's text beside it](docs/demo.png)

**Try it in your browser** before installing: https://bulkhead.bananafest-destiny.com/press/quick-initiative/ runs the real plugin code over a sample note and shows the note's text changing as you play.

## Start a fight

Write an `initiative` block, one combatant per line:

````
```initiative
Aria player init 17 hp 31 ac 16
Borin player hp 44 ac 18
3x [[Goblin]]
[[Bugbear]]
```
````

Switch to reading view (or live preview) and the block becomes a tracker. Press **Roll initiative**: creatures roll d20 plus their modifier, players keep the number you gave them (a player with no `init`, like Borin here, rolls a plain d20), and everyone is sorted. **Next** moves the turn and counts rounds.

The command **Insert initiative block** drops a starter block at the cursor.

## Your party

Write your players once, under **Settings → Quick Initiative → Party**, one per line in the same format:

```
Aria hp 31 ac 16 init +3
Borin hp 44 ac 18
```

Then a line that says `party` in any initiative block brings them all in, as players:

````
```initiative
party
3x [[Goblin]]
```
````

On the first change (rolling initiative, say), the players are written into the note in place of `party`, so the fight records who was there. A player with an `init +3` modifier is rolled with the creatures; give one a plain number at the table (`init 17`) and it's kept. When you have a party, **Insert initiative block** starts with `party`.

## Creature notes

Link a creature note and its numbers fill in by themselves. Quick Initiative reads the frontmatter that Fantasy Statblocks uses:

```yaml
---
statblock: true
hp: 7
ac: 15
hit_dice: 2d6
stats: [8, 14, 10, 10, 8, 8]
---
```

HP comes from `hp`, AC from `ac`, and the initiative modifier from Dex (the second of `stats`), or from an `initiative` or `modifier` field if the note has one. Turn on **Roll creature HP** in settings to roll `hit_dice` instead of taking the average. Creatures kept only in Fantasy Statblocks' own bestiary (not as notes) are not read; give them `hp` and `ac` on the line.

## At the table

| Do | How |
| --- | --- |
| Damage or heal | click the HP box, type an amount, press Damage (or Enter) or Heal |
| Set a player's roll | click the initiative circle |
| Add a condition | hover a row, click **+ condition** and type it (`prone, poisoned` adds two); click a condition to remove it |
| Add mid-fight | type in the add box: `2x [[Goblin]]`, `Cleric player init 14 hp 22`, `Wolf hp 11 ac 13 init +2` |
| Open a creature's note | click its name |
| Remove someone | the × on the row |

Creatures at 0 HP are greyed out and skipped on their turn. Players are never skipped.

## The text format

Every change is written back into the block, so you can also just edit the text:

```
round 2
> Goblin 2 [[Goblin]] init 14 mod +2 hp 5/7 ac 15 (prone, poisoned)
Aria player init 12 hp 31/31 ac 16
```

| Write | Meaning |
| --- | --- |
| `round 2` | the round; leave it out before the fight starts |
| `>` at the start | whose turn it is |
| `[[Note]]` | the creature note to read numbers from |
| `3x` or `x3` | that many copies, numbered |
| `player` | a player character: keeps their initiative, never skipped |
| `init 14` / `init +2` | the initiative roll / the modifier |
| `mod +2` | the modifier |
| `hp 5/7` or `hp 7` | current and max HP |
| `ac 15` | armor class |
| `(prone, poisoned)` | conditions |

Opening a note never changes it. Numbers read from creature notes are written into the block the first time you change something.

## For other plugins

Each change fires a workspace event with the round, whose turn it is, and everyone's initiative, HP and conditions:

```ts
this.registerEvent(this.app.workspace.on('quick-initiative:change', (e) => console.log(e.round, e.current)));
```

## Privacy

Quick Initiative does not use the network, has no accounts, collects nothing and sends nothing. It only edits the `initiative` block it is drawing.

## Install

From Obsidian: open Settings → Community plugins. A new vault starts in Restricted mode, with no Browse button: press **Exit Restricted mode** (not **Turn on and reload**, which turns Restricted mode back on). Then press **Browse**, search "Quick Initiative", press **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from [the latest release](https://github.com/WickedCreativeSystems/quick-initiative/releases/latest) into `<your vault>/.obsidian/plugins/quick-initiative/`. Make the `plugins` and `quick-initiative` folders if they aren't there. `.obsidian` is a hidden folder, so turn on hidden files in your file manager to see it. Then open Settings → Community plugins, press **Exit Restricted mode** if it shows, press the reload button (the circular-arrow icon) next to Installed plugins, and switch Quick Initiative on.

## Also from this maker

- [Mapsmith](https://github.com/walkertbrown/mapsmith): towns, dungeons and ships drawn from a seed right in your note, with numbered places you can click for a name, a hook and a note. Press **Explore** to walk a dungeon room by room. Free, with a $6 Pro save that brings any map into Foundry, Atlas VTT or Roll20 with its walls and doors (walls in Roll20 need a paid Roll20 plan).
- [Dice Tray](https://github.com/walkertbrown/dice-tray): rolls dice, random tables and note sections inline, and reads Dice Roller's `dice:` syntax.
- [Session Log](https://github.com/walkertbrown/session-log): a quick log for game night. With it installed, fights log themselves: when they start, each round, every hit, heal and condition, who goes down, how many rounds.
- [Encounter Builder](https://github.com/walkertbrown/encounter-builder): plan fights against the 5E XP budget, then start them in Quick Initiative.
- [Tabletop Clocks](https://github.com/walkertbrown/tabletop-clocks): segmented clocks for danger, plans and factions, ticked with a click and kept as text in the note.

## Source

https://github.com/walkertbrown/quick-initiative

## On your players' phones

[DM Screen](https://github.com/walkertbrown/dm-screen), from the same maker, shows this turn order on your players' phones as you play: whose turn it is, the round, hit points and conditions. They open a link or a QR code in any phone browser, with nothing to install. DM Screen is paid ($12 once, on itch.io) with a free one-hour trial. Quick Initiative stays free.

With DM Screen installed, the **Players** button in the tracker starts sharing and sends the fight to their phones straight away.

### Ads

Quick Initiative shows one static ad, inside its own tracker: the **Players** button. Without DM Screen installed, pressing it opens a short note about DM Screen with a link to its page. Nothing is loaded from the internet to show it, and the link opens only if you click it. Turn the button off under **Settings → Quick Initiative → Players button**.

## Playing alone

[Solo Oracle](https://github.com/walkertbrown/solo-oracle), from the same maker, is for games with no GM: ask it yes or no, frame scenes, keep threads and people, and roll on your own tables, with every answer written into the note. It's free.

## Build

```
npm install
npm test
npm run build
```

MIT licensed.

## All four paid tools for $20

[The Tabletop Toolkit](https://bulkhead.bananafest-destiny.com/go/bundle/quick-initiative) on itch has DM Screen, Mapsmith Pro, Solo Oracle Pro and Bulkhead (a starship deck-plan maker). Bought one by one they cost $36. Together they are $20 until 1 January.

The plugin's settings tab shows the same link, as one fixed line at the bottom. It is part of the plugin, loads nothing from the internet, and only opens the page if you click it (the click goes through our site, which counts it).
