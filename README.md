# Bugbear's Loadout Tracker for 5e
_Available to [Bugbear's Den Patreon](https://www.patreon.com/cw/thatlonelybugbear) subscribers at Vanguard tier or higher._

BLT5e manages hands, equipment, improvised weapons, thrown items, and loot pickup. Requires Foundry VTT 14.367 or later and D&D5e 6.1.2.

## Open the tracker

Select an owned token and press **Ctrl+Shift+A**, or choose **Bugbear’s Loadout Tracker** from **Bugbear’s Den Tools** in the left sidebar. Players can also open it for their assigned character with no token selected.

## Hands and controls

Select weapons and shields in the hand dropdowns. Selections save immediately. Click **Main**, **Offhand**, or another hand label to toggle that item’s sheet.

| Control | Action |
| --- | --- |
| **Use** | Use the item normally |
| **Shift+Click Use** | Quick-use the remembered activity or the first available activity |
| **Ctrl+Shift+Click Use** | Roll damage, reusing a matching attack when available |
| **Drop** | Drop one copy |
| **Shift+Click Drop** | Aim a throw |
| **Ctrl+Shift+1–9**, **Ctrl+Shift+0** | Use hands 1–9 or hand 10, even with the tracker closed |

Hand shortcuts can open a target picker for single-creature activities. Click a visible creature on the same level, or press Escape or right-click to cancel. Change shortcuts under **Configure Controls**.

- GMs can change **Number of Hands** or enable **Override Restrictions**. Extra hands grant no extra attacks or actions.
- Two-Handed weapons reserve another hand. Choose a Versatile weapon’s grip in the D&D5e attack dialog.
- Secondary hands accept shields and Light weapons. Dual Wielder or Enhanced Dual Wielding also permits eligible one-handed melee weapons.
- **Equipment use checks** offers **Ignore** (default), **Warn**, or **Block**. Checks run before activity use and after attack-dialog configuration, including rolls from existing chat cards. They cover equipment, saved hand selections, Two-Handed attacks, and the free hand needed for loading ammunition. The 2024 Crossbow Expert feature supplies its crossbow exception. Natural weapons, unarmed attacks, and spells are exempt. Feature checks follow the feature’s 2014 or 2024 rules. If the feature does not specify a version, they follow the world’s **Rules Version** setting.

## Improvised weapons, throws, and loot

Choose **Improvised Weapon…** in a hand dropdown to name an object and pick Bludgeoning, Piercing, or Slashing damage. It deals 1d4 damage, has 5 ft reach and a 20/60 ft throw range, and uses Tavern Brawler proficiency when applicable. With one target and an AC5e distance measurement, BLT5e picks Melee within reach and Throw beyond it. Otherwise, choose the activity yourself. Range penalties come from configured automation or the GM.

**Shift+Click Drop** to aim at a creature or an empty spot. Click a creature to attack or click the ground to throw without an attack. Escape or right-click cancels. Weapons with Thrown keep their normal statistics. Other weapons and shields use improvised stats, with Bludgeoning first and an eligible original Piercing or Slashing type as another damage choice. Thrown improvised objects are consumed, and their damage cards still work afterward.

Drops, explicit throws, and pickups require an active GM. **Drop** is also available in weapon and shield inventory menus. Other creatures receive picked-up items unequipped and unattuned. The original owner can recover an existing stack with its current equipment and attunement state, and a hand can be restored after a drop if it is still free and eligible.

Click a visible pile and choose **Take**. The default pickup range is **one grid space**, including elevation. The token must be on the same scene and level with a clear path. A GM can **Shift+Click Take** to bypass distance. Ordinary D&D5e thrown attacks do not create loot piles.

## Recover ammunition

BLT5e tracks ammunition spent on attacks during combat. Once the fight is over, run this GM Script macro before removing the encounter from the Combat Tracker. By default it uses the active combat.

```js
await blt5e.cleanupCombatAmmunition();
```

If you already removed the encounter, pass its Combat UUID to the macro, for example `await blt5e.cleanupCombatAmmunition("Combat.YOUR_ID")`. Recovery returns half the spent ammunition, rounded down. Magical ammunition is left to the GM to resolve.

## Flags for system rules and effects

| Flag under `flags.blt5e` | Type | Meaning |
| --- | --- | --- |
| `equippedWeapons` | Number | Equipped weapon copies with positive quantity, excluding shields, natural weapons, and unarmed strikes. A two-handed weapon counts as 1. Two daggers assigned from a stack with two copies count as 2. |
| `equippedFocus` | Boolean | An equipped item with the Focus property and positive quantity |
| `hasFreeHands` | Boolean | At least one tracked hand is free. An assigned weapon with the Two-Handed property occupies two hands. |
| `isDueling` | Boolean | Exactly one equipped weapon, selected as a one-handed melee weapon |
| `isDualWielding` | Boolean | Two or more selected, equipped one-handed melee weapon copies |

D&D5e provides armor and shield as an Item or `null` at `system.attributes.ac.equippedArmor` and `system.attributes.ac.equippedShield`.

In AC5e, you can use `flags.blt5e.hasFreeHands` and `flags.blt5e.equippedFocus` as inputs to your own spell-component rules.

For native damage Change conditions, use `roll.blt5e.equippedWeapons` (Number) or `roll.blt5e.isDueling` (Boolean). These use the equipment at the time of the associated attack, even if a weapon has since been thrown. Standalone damage uses current equipment. For actor effects such as AC bonuses, use the live actor flags.

<details>
<summary>Active Effect examples</summary>

These examples use the native D&D5e Active Effect changes and **Change conditions**. Add an enabled effect to the appropriate feature item and enable transfer to its actor. Owning that item supplies the feature prerequisite; the equipment flags do not grant features themselves. Remove any equivalent existing bonus to prevent stacking.

| Feature | Change type | Change key | Value |
| --- | --- | --- | --- |
| Dueling | Bonus (`dnd5e.bonus`, under Rules) | `damage` | `2[Dueling]` |
| Dual Wielder (2014) | Add | `system.attributes.ac.bonus` | `1` |

The optional `[Dueling]` label identifies the bonus in chat messages. You can omit it and use `2` for the same damage bonus.

For damage, use the **Rules > Bonus** change type, rather than an ordinary Add change to a damage formula. The system registers the rule during preparation and evaluates its Change conditions using the actual damage roll context. Keep attack-specific filters on the **change**, not the effect's overall conditions, which can be evaluated before attack context exists. AC uses an ordinary Add change because its equipment condition is available during actor preparation.

The JSON below describes the native filter definitions: `k` is the data path, `o` the comparison, and `v` the value. An array means all conditions must pass. Enter the equivalent rows/groups in the Change conditions editor; use actual Boolean values and numbers, not their quoted text equivalents. Paths in filters have no leading `@` or `system.`; the effect's change key still uses `system.` for actor attributes.

**Dueling**

`roll.blt5e.isDueling` checks which weapon you were holding. The other conditions check how you used it. The example covers weapon attacks with standard melee weapons, including native throws, and excludes two-handed attacks and improvised throws.

```json
[
  { "k": "roll.blt5e.isDueling", "o": "exact", "v": true },
  { "k": "roll.attack.classification", "o": "exact", "v": "weapon" },
  { "k": "item.type.value", "o": "in", "v": ["simpleM", "martialM"] },
  { "o": "NOT", "v": { "k": "roll.attack.mode", "o": "exact", "v": "twoHanded" } }
]
```

**Dual Wielder (2014)**

```json
[
  { "k": "flags.blt5e.isDualWielding", "o": "exact", "v": true }
]
```

</details>

## Support

Open **Module Support > Links** for documentation, issues, Discord, Ko-Fi, and Patreon.
