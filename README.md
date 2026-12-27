# GDC AR Lib

Library of features for mission makers. Arma Reforger mod made by the Grèce de canards community, [published on the Workshop](https://reforger.armaplatform.com/workshop/690756F509F253EB).

- **Players:** teleport with time skip, virtual mortar fire support
- **Map:** areas and icons shown on the in-game map
- **Radios:** Coalition VON frequencies per slot
- **AI:** soldiers who hold their position, random patrol in an area, artillery served by AI, AI group always active
- **Mission logic:** Scenario Framework trigger on a TILW flag, entity that follows the nearest player

User guide: [GDC AR Lib on the GDC wiki](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:gdc_ar_lib) (in French).

[Changelog](CHANGELOG.md) · [Backlog](BACKLOG.md)

## Use

Tick GDC AR Lib in **Open with Addons** when you start the Workbench, and list it in the server mods, **after GDC RL Fixes**. Do not make it a dependency of a mission addon: it could then load before GDC RL Fixes, and TILW's respawn tickets would stop working.

It depends on TILW and Coalition VON, and on no lobby: it works with Reforger Lobby or another one.

The tools to test and publish this mod are in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods): clone both in the same parent folder.

## License

[Arma Public License Share Alike (APL-SA)](LICENSE), © 2025-2026 tanin69 / Grèce de canards. When you reuse this work, credit **"tanin69 / Grèce de canards"**.

APL-SA in short (only the full text is binding): you may adapt and share this material if you credit the author, do not use it commercially, use it in Arma games only, and share what you build from it under the same license.

Exceptions:

- **CPC badge**, the GDC emblem, in the addon's `thumbnail.png`: derived from the *Canard PC* magazine and used with its permission. Do not reuse it without Canard PC's permission.
- **Bohemia Interactive content**: some files modify or build on Arma Reforger files. Our changes are under APL-SA; the original content remains Bohemia Interactive's, under its own terms.

## History

Until December 2026 this mod was in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods), with the other GDC mods. Its history was kept; pull requests 1 to 16 are in that repository.
