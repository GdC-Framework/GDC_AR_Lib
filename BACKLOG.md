# Backlog

Travaux à faire sur GDC AR Lib, sans ordre de priorité imposé. Un point terminé est retiré d'ici ; s'il est publié, il passe dans le [changelog](CHANGELOG.md).

## GDC AR Lib

### Réduire les dépendances de l'addon

`addon.gproj` déclare TILW et Coalition VON : toute mission qui charge GDC AR Lib entraîne ces mods, même si elle n'utilise pas les fonctions concernées.

| Mod | Origine relevée dans le code |
|---|---|
| TILW | `GDC_ArtilleryFireSupportComponent` (module d'artillerie IA) : déclenchement par flag de mission |
| Coalition VON | `GDC_SCR_GroupsManagerComponent_SlotRadios` (radios par slot) |

### Appui feu

- Regrouper les appuis d'une mission dans une seule entité portant la liste de ses appuis. Une première tentative a été annulée le 2026-10-30 : à refaire avec Workbench fermé, code, prefab et layer changés d'un seul coup.
- Étendre le module à d'autres appuis : aérien, CAS, logistique.

### Radios par slot

- Corriger la description de `m_sGDC_LongRangeFrequency` : elle dit que les radios de véhicules sont réglées sur cette fréquence, or aucun script GDC ne le fait plus.
- Dérouler les tests sur serveur dédié (préréglages par slot, reconnexion, respawn). Ils étaient encore à faire en octobre : à confirmer.

### Sac radio avec rangement pour la longue portée CVON

Le combiné partagé de CVON (*Grab Handset* sur le dos du porteur, cordon de 3 m) exige un manpack : une radio longue portée CVON portée **et** un sac radio sur le dos, c'est-à-dire un sac portant un composant radio, même désactivé (`CVON_Manpack.IsWearingRadioBackpack`). Les sacs radio du jeu de base (AN/PRC-77, R-107M) n'ont aucun rangement : leur seul composant d'objet est `SCR_DeployableInventoryItemInventoryComponent` (point de réapparition déployable). Le FILBE radio de RHS non plus. La radio CVON (PRC-117, R-168 : 1,3 kg, volume 300, 10×10×10) doit donc aller ailleurs.

Prefab enfant dans GDC AR Lib, par exemple `GDC_Radio_ANPRC77_Backpack.et` (puis R-107M au besoin) :

- Couper la radio vanilla, comme les sacs « inert » de CRF : `BaseRadioComponent` et `SCR_RadioComponent` désactivés. Le sac reste reconnu par CVON.
- Remplacer le composant d'objet, sans en ajouter un second (les deux héritent d'`InventoryItemComponent`) : désactiver `SCR_DeployableInventoryItemInventoryComponent`, ajouter `SCR_UniversalInventoryStorageComponent` avec les attributs de la PRC-77 (nom, icône, poids, 2×2, `SLOT_BACKPACK`) et un `m_fMaxWeight`. Variante : `SCR_FilteredInventoryStorageComponent` limité aux radios.
- Retirer le déploiement : `SCR_RestrictedDeployableSpawnPointComponent` désactivé, actions de déploiement remplacées par celles d'un sac (ouvrir, s'équiper, ramasser).
- Garder `BaseLoadoutClothComponent`, le maillage et les sons.
- Choix à faire : rangement libre ou réservé aux radios, poids maximum.

Tests, d'abord sur Arland : inventaire (s'équiper, ranger et sortir la radio, poids) ; sac posé puis ramassé, mort du porteur ; radio rangée réglée par les radios par slot ; sur dédié avec deux clients, *Grab Handset* et haut-parleur du porteur.

Repli sans prefab : `m_bManpackNeedsRadioBackpack` à 0 sur `CVON_VONGameModeComponent`. Toute radio longue portée portée compte alors comme manpack, rangée dans un sac ordinaire, sans le visuel du poste dorsal.

### Filtre de notifications

Le réglage `m_bDisableNotifications` (Community) ou `m_bDisableChat` (RL) des lobbies bloque toutes les notifications des joueurs vivants sauf les pings GM (400-499), dont les résultats d'examen ACE (ajoutés à `ENotification` sans numéro fixé). Sous RL, on ne peut donc pas couper le chat sans couper ACE. Un filtre GDC qui ne masque qu'une liste serait la seule façon de le faire.

- D'abord, regarder en jeu ce qui s'affiche avec le réglage à 0. `PS_GameMode_Lobby.et` règle déjà `m_iKillFeedType` à `DISABLED`, et `SCR_NotificationSenderComponent` peut couper les départs (`m_bShowPlayerLeftNotification`) : le filtre n'est peut-être plus nécessaire.
- Si le filtre reste utile : un prefab à poser dans la mission (présent, il active le filtre) ; liste des notifications masquées dans un `.conf`, un par défaut dans GDC AR Lib, remplaçable par mission ; ne bloquer que ce qui est listé ; ne pas dépendre du lobby.
- Laisser tout voir aux admins et aux joueurs morts ou spectateurs (détection vanilla à vérifier au lobby, au briefing et en spectateur).
- Décider du sort des messages du GM (700 et plus) et de `PLAYER_TELEPORTED_SELF` (117) avec le module `GDC_Teleport`.
- Tester sur serveur dédié avec un client non admin (un admin voit les résultats ACE malgré le filtre).

### Équipages TILW loin des joueurs

Loin des joueurs, l'équipage d'un véhicule TILW ne monte pas (IA en LOD max). Tester d'abord sur Arland si `GDC_ForceGroupActiveLODComponent` sur un groupe nommé (`m_entityName` du groupe d'équipage) suffit ; sinon, une relance de la montée. Les tireurs en `m_useIdleGroups` ont leur propre groupe.
