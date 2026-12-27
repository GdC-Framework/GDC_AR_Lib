# Backlog

Work to do on GDC AR Lib, in no particular order. A finished item is removed from here; once published, it goes to the [changelog](CHANGELOG.md).

## GDC AR Lib

### Reduce the addon's dependencies

`addon.gproj` declares TILW and Coalition VON: any mission that loads GDC AR Lib brings in these mods, even if it does not use the features concerned.

| Mod | Origin found in the code |
|---|---|
| TILW | `GDC_ArtilleryFireSupportComponent` (AI artillery module): triggered by a mission flag |
| Coalition VON | `GDC_SCR_GroupsManagerComponent_SlotRadios` (per-slot radios) |

### Fire support

- Group a mission's supports in a single entity that holds the list of its supports. A first attempt was cancelled on 2026-10-30: to be redone with the Workbench closed, changing code, prefab and layer all at once.
- Extend the module to other supports: air, CAS, logistics.

### Per-slot radios

- Fix the description of `m_sGDC_LongRangeFrequency`: it says that vehicle radios are set to this frequency, but no GDC script does so any more.
- Run the tests on a dedicated server (per-slot presets, reconnection, respawn). They were still to be done in October: to be confirmed.

### Radio backpack with storage for the CVON long-range radio

CVON's shared handset (*Grab Handset* on the carrier's back, 3 m cord) requires a manpack: a carried CVON long-range radio **and** a radio backpack on the back, that is a backpack with a radio component, even a disabled one (`CVON_Manpack.IsWearingRadioBackpack`). The base game's radio backpacks (AN/PRC-77, R-107M) have no storage: their only item component is `SCR_DeployableInventoryItemInventoryComponent` (deployable spawn point). Neither does RHS's FILBE radio backpack. The CVON radio (PRC-117, R-168: 1.3 kg, volume 300, 10×10×10) therefore has to go somewhere else.

Child prefab in GDC AR Lib, for example `GDC_Radio_ANPRC77_Backpack.et` (then R-107M if needed):

- Turn off the vanilla radio, like CRF's "inert" backpacks: `BaseRadioComponent` and `SCR_RadioComponent` disabled. CVON still recognizes the backpack.
- Replace the item component instead of adding a second one (both inherit from `InventoryItemComponent`): disable `SCR_DeployableInventoryItemInventoryComponent`, add `SCR_UniversalInventoryStorageComponent` with the PRC-77's attributes (name, icon, weight, 2×2, `SLOT_BACKPACK`) and an `m_fMaxWeight`. Variant: `SCR_FilteredInventoryStorageComponent` limited to radios.
- Remove the deployment: `SCR_RestrictedDeployableSpawnPointComponent` disabled, deployment actions replaced by those of a backpack (open, equip, pick up).
- Keep `BaseLoadoutClothComponent`, the mesh and the sounds.
- To decide: free storage or radios only, maximum weight.

Tests, first on Arland: inventory (equip, store and take out the radio, weight); backpack dropped then picked up, death of the carrier; stored radio set by the per-slot radios; on a dedicated server with two clients, *Grab Handset* and the carrier's loudspeaker.

Fallback without a prefab: `m_bManpackNeedsRadioBackpack` at 0 on `CVON_VONGameModeComponent`. Any carried long-range radio then counts as a manpack, stored in an ordinary backpack, without the look of a back-carried set.

### Notification filter

The lobbies' `m_bDisableNotifications` (Community) or `m_bDisableChat` (RL) setting blocks every notification of living players except GM pings (400-499), including ACE examination results (added to `ENotification` without a fixed number). Under RL, the chat therefore cannot be turned off without turning off ACE's results. A GDC filter that only hides a list would be the only way to do it.

- First, look in game at what is displayed with the setting at 0. `PS_GameMode_Lobby.et` already sets `m_iKillFeedType` to `DISABLED`, and `SCR_NotificationSenderComponent` can turn off departures (`m_bShowPlayerLeftNotification`): the filter may no longer be needed.
- If the filter is still useful: a prefab to place in the mission (its presence enables the filter); list of hidden notifications in a `.conf`, a default one in GDC AR Lib, replaceable per mission; only block what is listed; do not depend on the lobby.
- Let admins and dead or spectating players see everything (vanilla detection to be checked in the lobby, in the briefing and as a spectator).
- Decide what to do with GM messages (700 and above) and `PLAYER_TELEPORTED_SELF` (117) along with the `GDC_Teleport` module.
- Test on a dedicated server with a non-admin client (an admin sees ACE results despite the filter).

### TILW crews far from the players

Far from the players, the crew of a TILW vehicle does not get in (AI at max LOD). First test on Arland whether `GDC_ForceGroupActiveLODComponent` on a named group (`m_entityName` of the crew group) is enough; otherwise, order them to get in again. Gunners with `m_useIdleGroups` have their own group.
