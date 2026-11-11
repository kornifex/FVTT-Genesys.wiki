This page lists what changed for players and GMs since this fork took over the system after release 0.2.19 of the original. Each change names the first release that has it: see the [releases](https://github.com/kornifex/FVTT-Genesys/releases) page for what is published. The [changelog](https://github.com/kornifex/FVTT-Genesys/blob/main/CHANGELOG.md) lists every change with its issue.

## Foundry versions
- **Foundry v13** (0.4.0): the sheets are rebuilt as ApplicationV2 windows, and run on Foundry v12 and v13.
- **Foundry v14** (0.5.0): the system runs on Foundry v13 and v14, and no longer on v12. A world still on Foundry v12 stays on 0.4.x: see [Foundry versions](https://github.com/kornifex/FVTT-Genesys#foundry-versions) in the README.
- **Detached windows** (0.5.0): on Foundry v14, a sheet and the Dice Roller work detached into their own window.

## Dice and checks
- **Difficulty in the Dice Prompt** (0.5.0): the roller can change the check's Difficulty. It starts from what asks for the check (a check link, a Critical Injury's severity), or from the world's default difficulty. Pool Modifications apply on top of it, and removing a die by hand doesn't lower it. It is picked by clicking one of five dice, and the level's name shows beside it.
- **Dice Roller button** (0.5.0): the chat controls have a button that opens the Dice Roller, like the `/gendr` command.
- **Silhouette** (0.5.0): characters and Adversaries have a Silhouette, 1 by default. An attack against a target two or more points larger is one difficulty easier, and against a target two or more points smaller, one difficulty harder.
- **Unranked Skill Checks** (0.3.0 for Adversaries, 0.4.0 for every actor): an actor can roll a skill of the Skills Compendium it doesn't have. The dice come from the skill's characteristic alone, but Pool Modifications for that skill still apply. The Dice Prompt lists it as "Unranked".
- **Check links** (0.4.0): the links of the `@check` enricher roll from journal entries, chat messages and item sheets. When a link upgrades a difficulty with no Difficulty die left to upgrade, a Difficulty die is added.
- **Pool Modifications** (0.4.0): they apply to every initiative roll, and update when the characteristic changes in the Dice Prompt. In 0.5.0, each one turns on and off alone, even when another effect has the same name.
- **Pool Modification sources** (0.5.0): in the Dice Prompt, the name of a Pool Modification that comes from a talent, an item or an effect opens its sheet, without closing the prompt. Manual Changes come below the effects' modifications, and always show.
- **Uncoupled skills** (0.4.0): under the Uncoupling Skills from Characteristics rule, every skill check rolls with a characteristic.
- **Hand-typed formulas** (0.3.1): a formula that repeats a die, such as `2da + 1da`, keeps the symbols of every term.

## Combat
- **Initiative Slots** (0.4.0): the Foundry v13 Combat Tracker lists Initiative Slots. A Claim of a slot already claimed, or by a combatant that already acted, is refused.
- **Turn order** (0.4.0): a Claim and the current turn stay on their Initiative Slot when a reroll or an Extra Slot changes the order. Each initiative roll fills its own slot after Extra Slots are added, and a claimed slot is rolled for its origin, not its claimant.
- **Sides** (0.4.0): a combatant is on the PC side when a player owns its actor, whatever its token's disposition.
- **Initiative Skill** (0.3.0): the chosen skill is shared between the GM and the players, and survives a reload. In 0.4.0, a combatant with no choice rolls Vigilance.
- **Initiative results** (0.4.0): leftover Failures and Threats count as no Successes and no Advantage.
- **Roll mode** (0.4.0): attack and initiative messages follow the chosen roll mode.
- **Story Points** (0.5.0): with several GMs connected, a player's Story Point spend is written once.
- **Acting GM** (0.6.0): when an action the GM carries out for a player fails, such as a Story Point spend or a Claim, the player is told why.
- **Expired effects** (0.4.0): an effect whose duration in rounds or turns has run out stops applying.
- **Defense** (0.4.0): an attack against a vehicle adds its defense and its target effects, and an Adversary's defense is capped at 4.

## Weapons and equipment
- **Weapon Profiles** (0.5.0): a weapon can have extra profiles, such as a dagger that is also thrown, each with its own skills, damage, Critical rating, range and qualities. Each profile has its own attack row. The weapon stays one item, with one Encumbrance and one Equipment State.
- **Attack Skill** (0.4.0): when a weapon lists several skills, the actor chooses the one they roll. With no choice, they roll the listed skill they have the highest rank in.
- **Worn Armor** (0.4.0): a character wears one armor. Equipping an armor puts the one worn before back to Carried, and only the worn armor adds its soak and defense.
- **Equipment State** (0.4.0): equipment is Equipped, Carried or Dropped; the Used state is gone. Weapons and armor apply their effects only while Equipped, other equipment while Carried. A consumable's effects never apply, and equipment put away in a container applies none.
- **Encumbrance** (0.4.0): an item with a negative encumbrance raises the threshold once per item of its quantity.
- **Containers** (0.4.0): nested containers no longer freeze the sheet.
- **Inventory** (0.5.0): a right-click on a row opens its menu under the pointer, and an item dropped on a row goes before or after it. In 0.6.0, the currency and encumbrance row sits at the bottom of the Inventory tab.
- **Attacks** (0.6.0): a weapon attacks from the Combat tab, no longer from the inventory.

## Characters and advancement
- **Character Creation** (0.4.0): characteristics can only be raised before the first XP award, and a skill rank bought then can't go above 2. A characteristic is raised from its base rating, without its Active Effects.
- **Talents** (0.4.0): ranking up a talent from the Talents tab checks the XP and the Talent Pyramid. A talent's tier stays from 1 to 5.
- **Super-characteristics** (0.4.0): a character can't mark a third one.
- **Skills** (0.5.0): a skill's icon opens its sheet, to read its description, on the character and Adversary sheets; its name still rolls the check. In 0.6.0, the character sheet opens wider (780px) so long skill names fit, and the rank's ↑ is a badge on its corner.
- **Names that roll** (0.6.0): on every sheet, a row's name rolls its check and its icon opens its sheet. A name that rolls shows no die: it glows under the pointer.
- **Characteristics** (0.6.0): each box fits its own name, with its ↑ beside the name.
- **Experience Journal** (0.5.0): undoing any entry asks for confirmation first, and says what the undo changes and the XP it gives back or takes. A talent purchase recorded without a link to its talent (very old sheets) is linked to it when the character has only one talent of that name.
- **Archetype and Career** (0.4.0): a skill added to a character becomes a career skill when their Career lists it, and removing an archetype deletes only the items it granted. In 0.5.0, a refused Archetype or Career says why, and the Career can be removed only while it can be replaced.
- **Wounds** (0.4.0): a token bar change never goes below 0, and a character's wounds stay at twice their threshold or less.
- **Critical Injuries** (0.4.0): Formidable injuries and critical hits show on the sheets.

## Vehicles
- **Crew** (0.4.0): deleting a vehicle with its crew, or a crew member of a deleted unlinked token, no longer raises errors. The vehicle's Skills tab updates when its Roles or its crew's skills change. In 0.5.0, an actor dropped on a passenger goes before that passenger. In 0.6.0, deleting several crew members at once removes them all from each vehicle.
- **Defense** (0.6.0): a vehicle's defense adds its Pilot's Defensive Driving, still capped at 4.

## House rules and settings
- **Ignore Talent Pyramid** (0.3.0): a world setting that lifts the Talent Pyramid. In 0.4.0 it also hides the pyramid summary, and asks for a reload when it changes.
- **Talent Tier Versions** (0.3.0): a world setting for talents with one item per tier.
- **Style** (0.3.1): a world setting, chosen by the GM for every user, with a Realms of Terrinoth color variant.
- **Validated settings** (0.6.0): an invalid value for a setting is refused before it is stored.
- **Magical Girl symbols** (removed in 0.6.0): the client setting, the font and the Dice So Nice dice are gone. A player who had picked those dice rolls Dice So Nice's standard ones.

## Look and feel
- **Palette** (0.3.0): the system's colors are CSS custom properties (`--genesys-<name>`) that a world or a module can override.
- **Icons** (0.3.1): the system only uses FontAwesome Free icons, so a few sheet icons changed (injuries, inventory, weapons, careers).
- **Counters** (0.6.0): quantity, damage, wounds, strain, hull trauma and system strain are compact steppers, whose − and + show under the pointer. A right-click on a counter takes nothing off: it opens its row's menu.
- **Row menus** (0.6.0): every row has a ⋮ menu of its actions, also opened by a right-click on the row or from the keyboard, and shown over everything else in its sheet.
- **Keyboard and screen readers** (0.6.0): every sheet action is a focusable button with a name, every sheet shows a focus ring, follows reduced motion and has accessible tabs, Escape closes a menu without closing the sheet, every prompt is answered from the keyboard and every field has a label. Dice symbols and pools read in words, to a screen reader and in their tooltips.
- **Contrast** (0.6.0): text reaches the WCAG ratios in both Styles, a Container's contents and the super-characteristic star included, and no meaning rests on color alone.
- **Descriptions** (0.5.0): an expanded row shows its whole description, however long, and a Combat tab or Talents tab row opens its description from a chevron. Descriptions, Pool Modifications and a Container's contents fold in one quick motion. In 0.6.0, every description folds with the same chevron.
- **Sheet height** (0.5.0): a sheet opens at its content's height, and an item sheet at three quarters of the screen at most, then scrolls. In 0.6.0, an item sheet opens at 560×440.
- **One look** (0.6.0): Weapon Profile stats, section headings and empty lists look the same on every sheet.
- **Story Point tracker** (0.5.0): the Player and GM pools are one pill at the top, beside the sidebar. The GM's count input closes on the same number.
- **Text editor** (0.5.0): sheets edit rich text in Foundry's own editor (toolbar, edit button on hover, Ctrl+S).
- **Confirmations** (0.5.0): deleting an item or lowering a skill asks first. In 0.6.0, every deletion confirms through one dialog.
- **Skills tab** (0.5.0): the skill categories are laid out in columns, top to bottom.
- **Headings** (0.4.0 and 0.5.0): rich-text headings look like Foundry's AppV1 windows. In 0.5.0, h3 and h4 have a thin rule below them in sheets, chat cards and journal text pages, and h4 is a little larger than the text.
- **Dice and links in text** (0.5.0): core dice (`/r 6d6`) keep Foundry's digits, Genesys glyphs are centred on the text's capitals, and content links on two lines no longer overlap.
- **Minimized sheets** (0.4.0): a minimized sheet collapses to its header.
- **Translations** (0.3.0 and 0.5.0): the French translation is improved, and strings that showed raw are localized. In 0.5.0, the French Formidable difficulty is « Exceptionnel ».

## For macro and module authors
- **0.4.0**: the sheets are ApplicationV2 windows. Their render hooks are `renderCharacterSheet`, `renderActorSheetV2`, `renderDocumentSheetV2` and `renderApplicationV2`, with an `HTMLElement`, instead of `renderActorSheet` and `renderItemSheet` with jQuery.
- **0.4.0**: equipment's `system.state` no longer accepts `used`.
- **0.4.0**: world migration 3 deletes the actor-side copies of item effects. Back up your world before updating: it can't be undone otherwise.
- **0.5.0**: a document's `system` is its subtype's DataModel; the `systemData` getters are gone.
- **0.6.0**: a combat's Claims and Extra Slots are `system.claims` and `system.extraSlots`, and a combatant's Initiative Skill `system.initiativeSkill`, rather than `flags.genesys.*`. A world migration moves them: back up your world before updating, as going back to 0.5.x afterwards shows those combats without them.
- **0.6.0**: the `genesys.useMagicalGirlSymbols` setting, the "Magical Girl Symbols" font and the `genesys-mg` Dice So Nice system are gone; a macro reading the setting throws.
