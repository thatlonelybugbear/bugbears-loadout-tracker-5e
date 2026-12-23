## 14.612.2


* **Minimize Tracker to Player List** adds a restore tab above the connected-player list when you minimize a tracker. Tabs stack when you minimize multiple trackers.
    * Double-click the tracker’s title bar to minimize it. Click its restore tab to bring it back.
* The Loadout Tracker has a shortcut in the Token HUD.
    * Right-click the **combat button** to open or close the tracker. If it’s minimized, right-click to restore it, then right-click again to minimize it.
    * With the tracker open, select another token to update the window in place.
* **Confirm Token HUD Combat Removal** is on by default to help prevent accidental removals when using the combat button. GMs can turn it off in world settings.
    * Left-click the combat button for a token already in combat to open a confirmation prompt. Choose **Exit Combat** or use the other button to open or close the Loadout Tracker.
    * Hold **Shift** while left-clicking to skip confirmation and remove the token from combat.
* Players can now choose to open the tracker automatically when combat starts or when their turn begins.
    * GMs set the world defaults. Players can override them and choose whether to include other creatures they own.
* Shields go in **Offhand** or an extra hand.
    * If a shield was assigned to **Main**, the tracker moves it to another hand when there’s room.
* Dropped weapons and shields keep their small loot-pile size after a world reload.

## 14.612.1.2

* Weapons and shields stored in containers are excluded from the hand picker. Move them to the main inventory before assigning, dropping, or throwing them.
* Picking up a dropped item puts it in the main inventory if its original stack is stored in a container.
* Removed the duplicate **Roll thrown damage** button. Use the standard D&D5e **Damage** action on the chat card.
* Added the Boolean actor flag `flags.blt5e.hasFreeHands` for rules that check whether an actor has a free hand. A weapon with the Two-Handed property occupies two tracked hands.
* Loot-pile compatibility
    * Hide NPC Names leaves loot-pile names visible without adding **(Hidden)**.
    * BG3 HUD skips hotbar updates for temporary loot piles, preventing a save error when the last item is picked up.

## 14.612.1.1

* Fixed token hover and click highlights while **Bugbear’s Den Tools** is active. Switch back to **Token Controls** to select tokens on the canvas.

## 14.612.1

Initial release of **Bugbear’s Loadout Tracker for 5e**.

* Open and use the tracker
    * Select an owned token, then press **Ctrl+Shift+A** or choose **Bugbear’s Loadout Tracker** from the **Bugbear’s Den Tools** group in the left scene controls sidebar.
    * Click **Main**, **Offhand**, or another hand label to toggle the selected item’s sheet.
    * Click **Use** for normal item use or **Shift+Click Use** to quick-use the remembered activity.
    * **Ctrl+Shift+Click Use** rolls damage without using the item again and reuses a matching attack’s context when available.
    * Click **Drop** to drop one copy as loot or **Shift+Click Drop** to aim a throw.
    * **Ctrl+Shift+1–0** uses hands 1–10.
    * Choose weapons and shields in the hand dropdowns. GMs can configure additional hands or override hand restrictions. Standalone changes save automatically. The **Equipment use checks** setting can ignore, warn about, or block invalid equipment use.
* Improvised weapons and loot
    * Choose the improvised weapon option in a hand dropdown to request a temporary weapon. It deals 1d4 physical damage and has 5 ft reach and a 20/60 ft thrown range.
    * Throw an ordinary weapon as an improvised attack with Bludgeoning as the default and the weapon’s eligible Piercing or Slashing type as an alternative. Damage cards remain usable after the thrown item leaves the inventory.
    * Click a dropped item pile to pick it up with an owned actor. Pickup checks level, distance, and blocking walls. The original owner can regain eligible equipment and attunement state. Another creature receives the item in inventory.
* Actor flags for rules and effects
    * `flags.blt5e.equippedWeapons`. Current number of equipped weapon copies. A two-handed weapon counts as 1. Two equipped daggers from the same stack count as 2 if both are assigned to hands and the stack has at least two copies. Empty stacks, shields, natural weapons, and unarmed strikes are excluded.
    * `flags.blt5e.equippedFocus`. An equipped item with positive quantity and the Focus property.
    * `flags.blt5e.isDueling`. Exactly one equipped weapon, selected as a one-handed melee weapon.
    * `flags.blt5e.isDualWielding`. At least two selected, equipped one-handed melee weapon copies across the actor’s hands.
    * For damage linked to a weapon attack, `roll.blt5e.equippedWeapons` is the count saved for that attack and `roll.blt5e.isDueling` is its saved Dueling eligibility. A thrown weapon still counts for that attack’s damage after it leaves the actor’s inventory.
