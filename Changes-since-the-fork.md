This page lists what changed for players and GMs since this fork took over the system after release 0.2.19 of the original. Each change names the first release that has it: see the [releases](https://github.com/kornifex/FVTT-Genesys/releases) page for what is published. The [changelog](https://github.com/kornifex/FVTT-Genesys/blob/main/CHANGELOG.md) lists every change with its issue.

## Foundry versions
- **Foundry v13** (0.4.0): the sheets are rebuilt as ApplicationV2 windows, and run on Foundry v12 and v13.
- **Foundry v14** (0.5.0): the system runs on Foundry v13 and v14, and no longer on v12. A world still on Foundry v12 stays on 0.4.x: see [Foundry versions](https://github.com/kornifex/FVTT-Genesys#foundry-versions) in the README.
- **Foundry v14 only** (0.7.1): the system runs on Foundry v14, and no longer on v13. A world still on Foundry v13 stays on 0.7.0, the same way.
- **Detached windows** (0.5.0): on Foundry v14, a sheet and the Dice Roller work detached into their own window.

## Dice and checks
- **Difficulty in the Dice Prompt** (0.5.0): the roller can change the check's Difficulty. It starts from what asks for the check (a check link, a Critical Injury's severity), or from the world's default difficulty. Pool Modifications apply on top of it, and removing a die by hand doesn't lower it. It is picked by clicking one of five dice, and the level's name shows beside it.
- **Dice Roller button** (0.5.0): the chat controls have a button that opens the Dice Roller, like the `/gendr` command.
- **Silhouette** (0.5.0): characters and Adversaries have a Silhouette, 1 by default. An attack against a target two or more points larger is one difficulty easier, and against a target two or more points smaller, one difficulty harder.
- **Unranked Skill Checks** (0.3.0 for Adversaries, 0.4.0 for every actor): an actor can roll a skill of the Skills Compendium it doesn't have. The dice come from the skill's characteristic alone, but Pool Modifications for that skill still apply. The Dice Prompt lists it as "Unranked".
- **Check links** (0.4.0): the links of the `@check` enricher roll from journal entries, chat messages and item sheets. When a link upgrades a difficulty with no Difficulty die left to upgrade, a Difficulty die is added.
- **Pool Modifications** (0.4.0): they apply to every initiative roll, and update when the characteristic changes in the Dice Prompt. In 0.5.0, each one turns on and off alone, even when another effect has the same name. In 0.7.1, an effect's Pool Modification has its own change type, Modify Dice Pool. In 0.7.5, the effect sheet offers 🎯 Combat Check, for every attack against the actor, melee or ranged, as Adversary needs.
- **Pool Modification sources** (0.5.0): in the Dice Prompt, the name of a Pool Modification that comes from a talent, an item or an effect opens its sheet, without closing the prompt. Manual Changes come below the effects' modifications, and always show.
- **Uncoupled skills** (0.4.0): under the Uncoupling Skills from Characteristics rule, every skill check rolls with a characteristic.
- **Hand-typed formulas** (0.3.1): a formula that repeats a die, such as `2da + 1da`, keeps the symbols of every term.
- **Default difficulty of a skill** (0.7.0): a skill of the Skills Compendium can carry its own Default Difficulty (Average on Brawl and Melee), which its checks open at. A character's skill shows it, and its Initiative, read-only.
- **Story Points from the Dice Prompt** (0.7.0): the roller spends a Story Point from the Dice Prompt to upgrade their ability once, and a GM a player's point to upgrade the difficulty; an Impossible task costs a point and takes no other spend. The Story Point rows' dice show in their colours. In 0.7.5, a player marks the point the GM spends to upgrade their check's difficulty: the GM pool loses it, the player pool gains it, and its chat message comes from the GM.
- **Encumbrance and weapon damage** (0.7.0): a character over their encumbrance threshold adds a Setback die per point over to their Agility and Brawn checks; a weapon with minor damage adds a Setback die to its attacks, with moderate damage a Difficulty die.
- **Descriptions in the Dice Prompt** (0.7.0): a Pool Modification row that comes from a quality or an attachment shows its description.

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
- **Defense** (0.4.0): an attack against a vehicle adds its defense and its target effects, and an Adversary's defense is capped at 4. In 0.7.0, cover, Guarded Stance and armor don't add up: the actor keeps the best; an Adversary's sheet shows its defense in play beside its stat block's. In 0.8.0, an attack is melee or ranged as its skill's Attacks field in the Skills Compendium says, whatever the weapon's range, and that picks the defense it meets and the melee-only or ranged-only Pool Modifications (prone, cover); a skill left to the weapon's range, such as a magic skill, works as before.
- **Attack Changes** (0.8.0): an actor's effect adds a whole number to the damage or the Critical rating of the actor's attacks, every combat check or melee or ranged ones only, once per rank of a talent. The Dice Prompt shows it on its effect's row, whose checkbox turns the whole effect on or off, and the attack card shows the changed damage and Critical rating with the effects counted.
- **Maneuvers and states** (0.7.0): Aim, Guarded Stance, cover and prone apply to combat checks. The Combat tab puts them on and takes them off, Aim and Guarded Stance included, with the token's states (Immobilized, Disoriented, Staggered…), which the token's status menu lists first.
- **Thresholds** (0.7.0): a character past their wound or strain threshold, or a nemesis past their strain threshold, is marked Incapacitated; a rival or a nemesis past their wound threshold is defeated. A character going past their wound threshold is offered a Critical Injury in the chat.
- **Critical Injuries** (0.7.0): a Critical Injury rolls on the world's Roll Table, from the attack card or the Combat tab, with the weapon's qualities' bonus, against the target the attack was rolled against. In 0.7.1, Vicious adds its bonus through its quality's effect, whatever the quality is called, and an effect's change to Critical Injury rolls keeps its value once saved. In 0.8.0, a weapon's attachment's change to Critical Injury rolls counts only for that weapon's attacks, and no longer for the injuries its wielder suffers; an armor's attachment's still counts whatever the weapon.

## Weapons and equipment
- **Weapon Profiles** (0.5.0): a weapon can have extra profiles, such as a dagger that is also thrown, each with its own skills, damage, Critical rating, range and qualities. Each profile has its own attack row. The weapon stays one item, with one Encumbrance and one Equipment State.
- **Attack Skill** (0.4.0): when a weapon lists several skills, the actor chooses the one they roll. With no choice, they roll the listed skill they have the highest rank in.
- **Worn Armor** (0.4.0): a character wears one armor. Equipping an armor puts the one worn before back to Carried, and only the worn armor adds its soak and defense.
- **Wearable Gear** (0.8.0): gear marked Wearable, such as a cloak or a ring, is Equipped from its row's menu or by a drop on the Equipped section, any number of pieces at once, beside the worn armor. Its effects apply while it is Equipped and outside a container, and its Worn Encumbrance, when set, counts instead of its encumbrance for one of its quantity while it is worn.
- **Equipment State** (0.4.0): equipment is Equipped, Carried or Dropped; the Used state is gone. Weapons and armor apply their effects only while Equipped, other equipment while Carried. A consumable's effects never apply, and equipment put away in a container applies none.
- **Encumbrance** (0.4.0): an item with a negative encumbrance raises the threshold once per item of its quantity.
- **Containers** (0.4.0): nested containers no longer freeze the sheet.
- **Inventory** (0.5.0): a right-click on a row opens its menu under the pointer, and an item dropped on a row goes before or after it. In 0.6.0, the currency and encumbrance row sits at the bottom of the Inventory tab.
- **Attacks** (0.6.0): a weapon attacks from the Combat tab, no longer from the inventory.
- **Qualities** (0.7.0): a quality dropped on a weapon or an armor is copied whole, its Active Effects scaled by its rank, and a quality's Item Changes count once, on the Weapon Profile that carries it. A prone character's own melee attacks take a Setback die.
- **Attachments** (0.7.0): an attachment installs on a weapon or an armor and takes its Hard Points, which the sheet shows. Its effects can change the item itself: damage, Critical rating, soak, defense, encumbrance.

## Magic
- **Spells** (0.7.0): spells and their Additional Effects are items, shown in a Magic tab that the sheet's menu can hide. A spell's row lists its effects by name, with their description as a tooltip. In 0.7.1, an Additional Effect is renamed on its spell's sheet. In 0.7.2, a spell names the skill whose ranks its Additional Effects' qualities count, Knowledge by default, which a player changes on their character's spell (Knowledge (Lore) in Realms of Terrinoth, say); an Additional Effect names none.
- **Casting** (0.7.0): a spell is cast from the Magic tab, its Additional Effects ticked in the Dice Prompt, some more than once (Range…); the difficulty follows the effects and the roller's changes, up to Formidable, and the caster suffers the strain.
- **Magic attacks and the Heal spell** (0.7.0): an attack spell makes a magic attack, and the Heal spell heals as a Medicine check does.

## Healing and recovery
- **Medicine** (0.7.0): the Medicine button of the Skills tab heals a patient (a character, or a rival or nemesis of the scene) at the difficulty of their state of health, two more on oneself. The healing card is applied once, by the healer who rolled or the patient's owner, through the GM. In 0.7.5, the check stays Easy up to half the patient's wound threshold rounded up, and a healer's Modify Healing effect, such as Surgeon's, adds to the wounds it heals, once per rank of its talent.
- **Rest** (0.7.0): End of encounter recovers strain, with the better of Discipline and Cool; a night's rest recovers all strain and a wound.
- **Healing skills** (0.7.0): the skill item marks the skills that heal wounds and recover strain.
- **Critical Injuries** (0.7.0): a character heals their own with the weekly Resilience check from its name, or with Medicine, two levels harder, from the button beside it.

## Characters and advancement
- **Character Creation** (0.4.0): characteristics can only be raised before the first XP award, and a skill rank bought then can't go above 2. A characteristic is raised from its base rating, without its Active Effects.
- **Talents** (0.4.0): ranking up a talent from the Talents tab checks the XP and the Talent Pyramid. A talent's tier stays from 1 to 5.
- **Super-characteristics** (0.4.0): a character can't mark a third one.
- **Skills** (0.5.0): a skill's icon opens its sheet, to read its description, on the character and Adversary sheets; its name still rolls the check. In 0.6.0, the character sheet opens wider (780px) so long skill names fit, and the rank's ↑ is a badge on its corner.
- **Names that roll** (0.6.0): on every sheet, a row's name rolls its check and its icon opens its sheet. A name that rolls shows no die: it glows under the pointer.
- **Characteristics** (0.6.0): each box fits its own name, with its ↑ beside the name.
- **Experience Journal** (0.5.0): undoing any entry asks for confirmation first, and says what the undo changes and the XP it gives back or takes. A talent purchase recorded without a link to its talent (very old sheets) is linked to it when the character has only one talent of that name.
- **Archetype and Career** (0.4.0): a skill added to a character becomes a career skill when their Career lists it, and removing an archetype deletes only the items it granted. In 0.5.0, a refused Archetype or Career says why, and the Career can be removed only while it can be replaced. In 0.8.0, an Archetype can grant a skill twice, for 2 ranks, and give ranks in non-career skills of the player's choice (its Non-career skill choices, 2 for the Human), which removing or replacing it takes back. Removing or replacing an Archetype or a Career no longer leaves a skill at rank -1, and a replacement keeps the ranks and the career mark of the skills both share.
- **Career skills from effects** (0.8.0): a talent, an Archetype or an ability it grants can make a skill a career skill through a Career Skill change, which prices its ranks as a career skill's. The Skills tab stars the skill, and its menu names the effect. A talent can't be undone while a rank bought later was priced as a career skill's through it alone.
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
- **Critical Injury Table** (0.7.0): a world setting, empty until the GM picks one of the world's Roll Tables.
- **Realms of Terrinoth Skills** (0.8.0): a second shipped Skills Compendium, `genesys.rot-skills`, with the setting's 33 skills (RoT p. 82), which the GM picks in the Skills Compendium setting.
- **Career-Only Magic Skills** (0.8.0): a world setting, off by default, for the alternate rule that lets a character buy ranks in a magic skill only when it is one of their career skills (CRB p. 212, RoT p. 115).

## Look and feel
- **Palette** (0.3.0): the system's colors are CSS custom properties (`--genesys-<name>`) that a world or a module can override.
- **Dark theme** (0.7.1): the sheets, prompts, chat cards, Combat Tracker and Genesys tooltip follow Foundry's light or dark theme, in both Styles. Foundry v14 starts in its dark theme; a sheet takes the light one alone from its configuration. In 0.7.3, a check's card keeps the light dice's symbols dark in the dark theme, and every symbol inside its die. In 0.8.0, a select's open list reads in the sheet's colours, in the dark theme too.
- **Roll cards** (0.7.1): a roll card's blocks line up with their headings, evenly spaced, and its dice no longer touch the Dice heading. In 0.7.4, a rolled die's symbols sit in the middle of the die.
- **Icons** (0.3.1): the system only uses FontAwesome Free icons, so a few sheet icons changed (injuries, inventory, weapons, careers).
- **Counters** (0.6.0): quantity, damage, wounds, strain, hull trauma and system strain are compact steppers, whose − and + show under the pointer. A right-click on a counter takes nothing off: it opens its row's menu.
- **Row menus** (0.6.0): every row has a ⋮ menu of its actions, also opened by a right-click on the row or from the keyboard, and shown over everything else in its sheet. In 0.7.5, a context menu's entries start with their icon, and their labels line up in one column.
- **Keyboard and screen readers** (0.6.0): every sheet action is a focusable button with a name, every sheet shows a focus ring, follows reduced motion and has accessible tabs, Escape closes a menu without closing the sheet, every prompt is answered from the keyboard and every field has a label. Dice symbols and pools read in words, to a screen reader and in their tooltips.
- **Contrast** (0.6.0): text reaches the WCAG ratios in both Styles, a Container's contents and the super-characteristic star included, and no meaning rests on color alone.
- **Descriptions** (0.5.0): an expanded row shows its whole description, however long, and a Combat tab or Talents tab row opens its description from a chevron. Descriptions, Pool Modifications and a Container's contents fold in one quick motion. In 0.6.0, every description folds with the same chevron. In 0.7.3, the Pool Modifications no longer fold, and their setting is gone.
- **Sheet height** (0.5.0): a sheet opens at its content's height, and an item sheet at three quarters of the screen at most, then scrolls. In 0.6.0, an item sheet opens at 560×440.
- **One look** (0.6.0): Weapon Profile stats, section headings and empty lists look the same on every sheet. In 0.7.3, the Dice Prompt's Pool Modifications, Additional Effects and Story Points share one layout, with what each row adds to the pool in one column, and its Roll and Cancel buttons match.
- **Story Point tracker** (0.5.0): the Player and GM pools are one pill at the top, beside the sidebar. The GM's count input closes on the same number.
- **Text editor** (0.5.0): sheets edit rich text in Foundry's own editor (toolbar, edit button on hover, Ctrl+S).
- **Confirmations** (0.5.0): deleting an item or lowering a skill asks first. In 0.6.0, every deletion confirms through one dialog.
- **Skills tab** (0.5.0): the skill categories are laid out in columns, top to bottom.
- **Headings** (0.4.0 and 0.5.0): rich-text headings look like Foundry's AppV1 windows. In 0.5.0, h3 and h4 have a thin rule below them in sheets, chat cards and journal text pages, and h4 is a little larger than the text.
- **Dice and links in text** (0.5.0): core dice (`/r 6d6`) keep Foundry's digits, Genesys glyphs are centred on the text's capitals, and content links on two lines no longer overlap.
- **Minimized sheets** (0.4.0): a minimized sheet collapses to its header.
- **Translations** (0.3.0 and 0.5.0): the French translation is improved, and strings that showed raw are localized. In 0.5.0, the French Formidable difficulty is « Exceptionnel ». In 0.7.0, the French names follow the French edition for guarded stance, cover, strategic range, attachments (« Amélioration ») and spell actions (Annulation, Augmentation, Guérison). In 0.8.2, Équipé, Équipement and Équipage take their accent, and Wearable Gear's French labels follow the Equipped state: « S'équipe » and « Encombrement équipé ».

## For macro and module authors
- **0.4.0**: the sheets are ApplicationV2 windows. Their render hooks are `renderCharacterSheet`, `renderActorSheetV2`, `renderDocumentSheetV2` and `renderApplicationV2`, with an `HTMLElement`, instead of `renderActorSheet` and `renderItemSheet` with jQuery.
- **0.4.0**: equipment's `system.state` no longer accepts `used`.
- **0.4.0**: world migration 3 deletes the actor-side copies of item effects. Back up your world before updating: it can't be undone otherwise.
- **0.5.0**: a document's `system` is its subtype's DataModel; the `systemData` getters are gone.
- **0.6.0**: a combat's Claims and Extra Slots are `system.claims` and `system.extraSlots`, and a combatant's Initiative Skill `system.initiativeSkill`, rather than `flags.genesys.*`. A world migration moves them: back up your world before updating, as going back to 0.5.x afterwards shows those combats without them.
- **0.6.0**: the `genesys.useMagicalGirlSymbols` setting, the "Magical Girl Symbols" font and the `genesys-mg` Dice So Nice system are gone; a macro reading the setting throws.
- **0.7.0**: a weapon's damage and Critical rating, and an armor's soak, defense and encumbrance, include their attachments' and qualities' effects in prepared data. A Prone state put on before the update keeps Foundry's data, without its dice, until it is turned off and on again. World migration 7 rewrites the In Cover and Guarded Stance effects of 0.7.0-rc.1 to provide defense.
- **0.7.1**: Foundry v14 only. An expired effect is marked in `duration.expired`, no longer `flags.genesys.expired` (world migration 8). Vicious adds to Critical Injury rolls through a `genesys.critical.inflicted` change on its quality's effect, no longer through its name (world migration 9 gives that effect to the Vicious quality and the weapons that have it). A Pool Modification change has the type `genesys.poolModification` rather than Foundry's custom type (world migration 10). In the dark theme, the Palette's paper and text roles are redefined on `.theme-dark`, so a world overriding them on `:root` only recolours the light sheets.
- **0.7.2**: the skill a quality rated by the caster's ranks counts is the spell's `system.ratingSkill`; `ratingSkill` is gone from the qualities of an Additional Effect and of a spell's copies (world migration 11 moves it onto each spell).
- **0.7.5**: the `genesys.spendStoryPoint` query takes the points of each pool, `{ player, gm }`, rather than `{ count }`, and the Acting GM refuses anything but whole counts with at least one point. A `genesys.healing.wounds` change adds a whole number to the wounds its actor heals with a Medicine check.
- **0.8.0**: a `genesys.careerSkill.<skill>` change makes a skill a career skill, so a skill is one when its stored flag says so or when an applied effect names it. A `genesys.attack.<damage|critical>.<combat|melee|ranged>` change adds a whole number to the damage or the Critical rating of its actor's attacks. Gear with `system.wearable` can be Equipped on a character. Whether an attack is melee or ranged comes from the Skills Compendium skill's `system.attackKind`, and from the weapon's range only when the skill leaves it to the range. No migration runs.
