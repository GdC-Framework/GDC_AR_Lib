# Changelog

Versions publiées sur le Workshop Bohemia, de la plus récente à la plus ancienne. Le texte de chaque version reprend celui publié sur le Workshop, en anglais : `ADDED`, `FIXED`, `CHANGED`

À compléter à chaque publication.

## GDC AR Lib

[Historique sur le Workshop](https://reforger.armaplatform.com/workshop/690756F509F253EB-GDCARLib/changelog)

### 1.9.1 - 2026-12-20

- REMOVED: Workbench plugin "GDC Import Loading Screens".

### 1.9.0 - 2026-12-18

- ADDED: Scenario Framework trigger condition GDC_CustomTriggerConditionsTilwFlag: the trigger waits for a TILW mission flag to be set (or cleared). Moved from the GDC Missions project, so every mission can use it.

### 1.8.0 - 2026-12-18

- ADDED: hold position waypoint (Prefabs/AI/Waypoints/GDC_AIWaypoint_HoldPosition.et), a Defend waypoint whose soldiers stay inside its radius even under fire: they shoot, change stance and heal, but do not move away. For a trench or a post: one post per soldier inside the radius. The GDC_AIHoldPositionSetting setting can be added to another waypoint.
- ADDED: random patrol waypoint (Prefabs/AI/Waypoints/GDC_AIWaypoint_RandomPatrol.et). The group walks to random points inside a polyline of the world, with a stop at each point, endlessly. Points in water or on steep ground are skipped, and several groups can share one waypoint.
- FIXED: a map area of only 2 points is shown as a line. With "Is Closed" checked (the prefab default), it was not drawn at all.

### 1.7.1 - 2026-12-09

- CHANGED: license set to Arma Public License Share Alike (APL-SA).

### 1.7.0 - 2026-12-09

- REMOVED: the library's own recheck of TILW mission events at the game start (added in 1.5.1). TILW does it itself, provided the lobby is loaded before GDC AR Lib in the server mods (with Reforger Lobby: Reforger Lobby, then GDC RL Fixes, then GDC AR Lib).

### 1.6.0 - 2026-12-01

- REMOVED: dependencies on Reforger Lobby Community and PSCore. The library does not use them and now works with any lobby. Nothing changes for GDC missions: the lobby is part of the modset.

### 1.5.1 - 2026-11-29

- FIXED: TILW mission events that are not pregame events now run at the game start when their condition is already true. Under Reforger Lobby, TILW missed the game start and waited for the next flag change.

### 1.5.0 - 2026-11-22

- ADDED: map icon markers (Prefabs/Markers/GDC_Marker_Icon_*.et), one prefab per icon image set: tactical icons (also hand-drawn), tasks, topographic icons, OPFOR, BLUFOR and INDFOR unit types. Color, size on the screen or in meters, rotation, label, description on hover, factions that see it. They need no lobby addon.

### 1.4.0 - 2026-11-11

- ADDED: Teleport module, optional line on the ground showing the gathering radius (GROUP and ALL_PLAYERS modes). White by default, width and decal material can be set. It follows the terrain only: roads, building floors and tall grass hide it. In the World Editor, the circle is shown while the module is selected.

### 1.3.0 - 2026-11-04

- REMOVED: GDC Loadout Editor. It moves to the new GDC Mission Maker Tools addon, a Workbench-only addon that is never a mission dependency. Missions and prefabs already edited with it are not affected.

### 1.2.1 - 2026-11-01

- ADDED: Teleport module, ALL_PLAYERS mode: a player of the minimum rank set on the module takes along all the players within the radius, whatever their group.
- ADDED: Teleport module, optional change of the game clock during the time skip. The set hour and minutes apply to all players in the world, at the first use of the module only. Players who stay behind don't get the black screen.
- CHANGED: Teleport module attribute m_fGroupRadius renamed m_fRadius. A value customised on an existing module returns to the default 30 m.

### 1.2.0 - 2026-11-01

- ADDED: Teleport module with time skip (Prefabs/Teleport/GDC_Teleport.et). Individual use, or group use where only the group leader triggers it and takes along the players gathered nearby. Options: fade and black screen durations, text, background image, game sound fade.
- ADDED: Map areas (Prefabs/Markers/GDC_Marker_Area.et), a polyline shown on the in-game map with outline and fill. Concave shapes supported. Also used to define fire support target areas.
- CHANGED: Virtual artillery module is now only available during the game phase: hidden from players in preview, briefing and debriefing, and requests are refused by the server.
- CHANGED: Prefab GDC_SupportZone renamed and moved to Prefabs/Markers/GDC_Marker_Area.et (same GUID).

### 1.1.0 - 2026-10-30

- ADDED: virtual artillery module

### 1.0.3 - 2026-10-14

- ADDED: per-slot radio frequencies (CVON) now accept a comma-separated list, one frequency per radio of the same type (e.g. "32000, 31000": 1st radio on the team net, 2nd on the squad net). A single value works as before.
- ADDED: Workbench plugin "GDC Import Loading Screens" (Resource Manager > Plugins), for mission makers.

### 1.0.2 - 2026-10-08

- ADDED: possibility to set radio frequences per slot (CVON)

### 1.0.1 - 2026-09-27

- Fixed another bug

### 1.0.0 - 2026-09-26

- ADDED: GDC Loadout Editor, first version

### 0.0.8 - 2026-09-19

- Added a scripted entity that follows the player closest to a reference.

### 0.0.7 - 2026-09-19

- Artillery fire support component: added a retry attempt if the crewman is not yet in the mortar.

### 0.0.6 - 2026-09-15

- ADDED: Improvements to GDC_ArtilleryFireSupport. Randomized firing order (each shot lands at a random position on the ring, with an increased delay between shots) and the ability to loop fire missions.

### 0.0.4 - 2026-07-15

- Added dependencies to TILW Mission Framework, PS Core and Reforger Lobby CE

### 0.0.3 - 2026-04-06

- Fixes GDC_ArtilleryFireSupport

### 0.0.2 - 2026-04-03

- Small fixes on default values for GDC_ArtilleryFireSupport prefab

### 0.0.1 - 2026-04-03

- Première publication, sans texte de version.
