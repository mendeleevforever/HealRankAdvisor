# Heal Rank Advisor

**Which rank of my heal should I cast?** Heal Rank Advisor answers that with one table. It lists every rank of every healing spell your character can use, shows how much each one heals per second and per point of mana, and works out each rank's healing power coefficient and base heal, using your gear, talents and level.

Made for **WoW Forever**.

---

## Getting started

1. Unzip the download and copy the `HealRankAdvisor` folder to:
   `World of Warcraft\_forever_\Interface\AddOns\HealRankAdvisor\`
2. Start the game. If **Heal Rank Advisor** doesn't appear in the AddOns list, fully restart the game client (a `/reload` isn't enough for a brand-new addon folder).
3. Click the **Lightwell** icon on your minimap, pick **Heal Rank Advisor** from the addon list button next to the minimap, or type **`/hra`**.

That's it. The table works straight away.

---

## Reading the table

Each spell gets its own block, with one row per rank.

| Column | What it means |
|---|---|
| **Spell / Rank** | The spell and its rank. Grey rows are ranks your level allows but that you haven't trained yet. |
| **Lvl** | The level the rank is learned at. |
| **Coef** | The rank's **healing power coefficient**: how much extra it heals for each point of healing power. For example, 0.857 means 100 healing power adds about 86 healing. |
| **Base** | The rank's **base heal**: what one cast heals with 0 healing power. |
| **Cast** | Cast time. *Inst* = instant, *ch* = channelled. |
| **HoT** | How long a heal over time lasts. |
| **Mana** | Mana cost. With Illumination it's the *average* cost per cast, after mana refunded by crits (shown in yellow). |
| **Crit** | Your chance to crit with this spell, talents included. |
| **Avg Heal** | The average amount one cast heals with your gear, crits included. |
| **HPS** | Healing per second: how fast the rank heals. |
| **HPM** | Healing per mana: how efficient the rank is. |
| **OOM** | How long until you run out of mana casting only this rank, back to back, from full mana. *never* means your regen covers the cost. |
| **OOM Heal** | How much you heal in that time. |

**HPS, HPM and OOM Heal are colour-coded within each spell**, from red (that spell's lowest) through yellow to green (that spell's highest), across the ranks you know. With **Highest rank only** ticked, the colours compare your spells with each other instead. This tells you at a glance which rank of *this* spell is fastest or most efficient. As a rule of thumb, a fast, high-HPS rank is for emergencies and a high-HPM rank is for long fights where mana matters.

**Coef and Base marked with ~** are estimates. They become exact once the addon has measured them (see below).

**Hover over any row** for the full breakdown: the spell's own tooltip, how much of the heal comes from your healing power, which talents affect it, crit details and more. **Hover a column header** for a short explanation of that column.

**Click a column header** (Spell, Coef, Base, Mana, Avg Heal, HPS, HPM, OOM, OOM Heal) to sort by it.

### Colours in the Cast, HoT, Mana and Crit columns

- **Normal** – straight from the game.
- **Yellow** – a talent changed this value (for example Holy Specialization adding crit, or Illumination lowering the average mana cost).
- **Green** – confirmed by your own cast (see *Confirming HoT durations* below).

---

## The options

The tick boxes along the bottom of the table change how the numbers are worked out. The same options are in the game's settings under **Esc → Options → AddOns → Heal Rank Advisor** (or type `/hra options`), together with a setting to hide the minimap button.

- **Crit** – counts the average value of critical heals. In WoW Forever heals over time can crit too, so every HoT tick counts.
- **Group heals** – multiplies heals like Prayer of Healing and Chain Heal by the number of people they hit.
- **Untrained ranks** – also shows ranks you could train at your level (in grey). Handy for deciding whether a trip to the trainer is worth it.
- **HoT HPS by duration** – for heals over time, shows healing per second on the target instead of healing per second of your casting time.
- **Highest rank only** – shows just the highest rank you know of each spell. If **Untrained ranks** is also ticked, higher ranks you could train still appear in grey.
- **Mana regen** – includes your mana regeneration in the OOM and OOM Heal columns (on by default). Hover the tick box to see your current regen.

Your options and the minimap button position are shared by all your characters.

---

## Keeping the table up to date

To save performance, Heal Rank Advisor **does nothing in the background**. It only recalculates when you:

- click **Refresh** (or right-click the minimap icon),
- change one of the options, or
- open it for the first time in a session.

The top line shows when the numbers were last calculated, for example *"Updated 19:55"*. **Click Refresh after you level up, train new ranks, change talents or change gear.**

---

## Getting the most accurate numbers

### Measuring coefficients and base heals

Avg Heal, HPS and HPM are always exact, because they come straight from the game's tooltips. **Coef** and **Base** start as estimates (marked **~**). The addon measures them exactly by comparing your spell tooltips at two different amounts of healing power:

1. Click **Refresh**.
2. Take off an item with healing power, wait a second, and click **Refresh** again.
3. Put the item back on and click **Refresh** once more.

Once your healing power has changed by 20 or more, the **~** disappears for every rank. Each character keeps its own measurements. They start over automatically when you level up or change talents, because both change the numbers.

- The game updates spell tooltips a moment after you change gear. If you click Refresh too quickly, the top line says *"Tooltips haven't caught up with your gear yet – click Refresh again"*. Just click Refresh once more.
- Re-opening the window shows the last results, so always click **Refresh** after changing gear.
- Hovering a row whose Coef still has a **~** tells you why, for example *"read at 312 healing power so far"*.
- Very old ranks can measure **0.000**: downranking means they get nothing from your healing power any more, so their heal doesn't change when your gear does.

### Confirming HoT durations

Some talents make heals over time last longer. To confirm a HoT's real duration:

1. Open the table.
2. **Out of combat**, cast the HoT (for example Renew) on yourself.
3. A chat message tells you how long it lasts. Click **Refresh** and its HoT value turns **green**.

Do this once per rank. Respeccing clears the confirmation, since your talents may have changed.

---

## Good to know

**Running out of mana.** The OOM columns assume you start with full mana and cast only that rank, as fast as you can. Spells with a cooldown (Penance, Holy Shock) are cast once per cooldown, and Healing Stream Totem once each time the totem ends. Heals over time are assumed to go on different targets. The numbers are averages: with Illumination, for example, the average mana it refunds is taken off every cast. Hover a row to see the cost per cast, the regen per cast, and the results with and without regen.

**Mana regeneration and the five-second rule.** In WoW Forever, mana from **Spirit** mostly stops for 5 seconds after each spell that costs mana (the "five-second rule"). **MP5 from gear keeps working** the whole time. Talents such as **Meditation** (Priest), **Reverence** (Paladin), **Reflection** (Druid) and **Mindfulness** (Shaman) let part of your Spirit regen keep going while you cast. The addon uses the game's own two numbers, regen while casting and regen while not casting, the same ones the character sheet shows. When you chain-cast you're always inside the five-second rule, so only the while-casting rate counts. Spells you can only cast every few seconds (because of a cooldown) also get some normal regen between casts.

If the game's while-casting number clearly leaves out one of those talents, the addon adds it, and says so when you hover the **Mana regen** tick box. In combat the game hides regen from addons, so the table uses the last values from out of combat. Regen buffs such as Blessing of Wisdom or Mana Spring Totem count only if they're on you when you click Refresh (and only if the game includes them in its numbers). Short effects like Spirit Tap and mana potions aren't predicted.

**Downranking.** In WoW Forever, once you are more than 17 levels above the level a rank is learned at, that rank's coefficient shrinks by 5% of its full value for every level, until it gets nothing from your healing power. That's why an old rank's **Coef** can be much lower than a newer rank's. Hovering a row tells you when that rank starts and stops fading.

**Power Word: Shield** is listed with your heals so you can compare it, even though it absorbs damage instead of healing. It never crits, and remember it only counts if the target actually takes that much damage. Weakened Soul stops you shielding the same person again for 15 seconds.

**Penance** fires 3 bolts over a 2-second channel. Its numbers cover all three bolts, and each bolt can crit. It has a 12-second cooldown.

**Light's Vigil** (Holy paladins) doesn't heal on its own: your next Holy Shock on the Vigil's target heals that target and their whole party, much like Prayer of Healing. Its row, marked **(+Shock)**, is the whole combo: the party heal from the Vigil's tooltip, the mana of both spells (Light's Vigil plus your highest Holy Shock rank) and the time of both casts (two global cooldowns, shown as *2 GCD*). Hover the row for the breakdown.

**Group heals.** Coef and Base are for one target. Avg Heal counts every target when **Group heals** is ticked.

**Divine Aegis** is included: when it's talented, the average shield from your critical heals is added to each heal (shown when you hover a row).

**Illumination** (Holy paladins) is included: crits with Flash of Light, Holy Light, Light's Vigil or Holy Shock can give back half the spell's base mana cost. The Mana column shows the average cost per cast after that refund, which raises HPM. Each cast refunds at most once: for Light's Vigil, the refund happens if at least one of the party heals crits. It depends on crits, so it's only counted while **Crit** is ticked.

**Talents** are read automatically, including cast time, HoT duration, healing, mana cost and crit talents. Crit talents count whether they name your heals, a school ("your Holy spells") or every spell, such as the Shaman talent Thundering Strikes ("all spells and attacks"). Crit that only applies to melee or ranged attacks is ignored. Type `/hra talents` to see what was found. Effects that only happen sometimes (like Inner Focus) aren't counted. Talents that increase healing or absorbs, such as Improved Renew or Improved Power Word: Shield, are already part of the spell's own tooltip, so the addon uses that value as it is and never adds them a second time.

**WoW Forever heals the addon doesn't know by name** are detected automatically and marked **(auto)**. Their Coef and Base are rough guesses until measured.

---

## Languages

Heal Rank Advisor is available in **English, German, French, Spanish, Portuguese and Russian**. It switches automatically to your game client's language: the table, tooltips, options and chat messages are all translated, and spell names are shown exactly as your game shows them.

The addon gets its numbers by reading spell and talent tooltips, and each language words them differently. English has been checked in game; the other languages use a reader written for their wording, which hasn't been tested on a real client yet. If something looks wrong in your language, `/hra debug` and `/hra talents` show what the addon read, and a screenshot of the spell's tooltip helps fix it.

On non-English clients, heals the addon doesn't know by name aren't detected automatically (the **(auto)** rows).

## The minimap button

- **Left-click** – open or close the table.
- **Right-click** – open the table and refresh it.
- **Drag** – move the button around the minimap.

Type `/hra minimap` to hide or show it. The addon list button next to the minimap works the same way, even with the minimap button hidden.

---

## Commands

| Command | What it does |
|---|---|
| `/hra` | Open or close the table |
| `/hra refresh` | Recalculate the table |
| `/hra options` | Open the addon's options in the game settings |
| `/hra talents` | List your talents and what they change |
| `/hra minimap` | Hide or show the minimap button |
| `/hra resetobs` | Forget confirmed HoT durations and coefficient measurements |
| `/hra errors` | Show any errors in a window you can copy from |
| `/hra debug` | Print the raw numbers for every row (for bug reports) |
| `/hra help` | List these commands |

---

## Something wrong?

- **A number looks off?** Click **Refresh** first. If you changed gear or talents since the last update, the table won't know yet.
- **A message says an error was caught?** Type `/hra errors`, press **Ctrl+A** then **Ctrl+C** to copy everything, and include it in your bug report.
- **Reporting a wrong value?** Hover the row and take a screenshot, and include the output of `/hra debug` if you can.
- **Settings or measurements not kept between sessions?** The addon saves everything through the game's normal saved-variables system, so this may be the game client rather than the addon. Make sure you exit the game normally (not by force-closing it), and report it if it keeps happening.

### Known limitations

- The numbers have only been verified on English clients; the other languages are untested (see *Languages*).
- Effects that only trigger sometimes (Inner Focus, Renewed Hope, Litany of Light) aren't included. Illumination is included as an average.
- Coef and Base marked **~** are estimates until measured.
- The OOM columns assume full mana and nothing but that one rank, with no breaks; real fights mix spells and pauses.

---

**Version** 1.8.1 · **Author** MendeleevForever · **CurseForge project** 1762670

Uses LibStub, CallbackHandler-1.0, LibDataBroker-1.1 and LibDBIcon-1.0 for the minimap button.
