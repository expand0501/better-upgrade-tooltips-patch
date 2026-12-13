# Better Upgrade Tooltips Patch

Patch for [Better Upgrade Tooltips](https://github.com/Verdatim25/Better-Upgrade-Tooltips-For-Stalker-GAMMA) by Verdatim25
(the version G.A.M.M.A. installs, or v1.1.1), for S.T.A.L.K.E.R. Anomaly / G.A.M.M.A. By Expand.

**[Download](https://github.com/expand0501/better-upgrade-tooltips-patch/releases)**

## What it fixes

Better Upgrade Tooltips reads the item for its upgrade stat lines only from the workbench and from item tooltips.
In a technician's upgrade window it used the last item you looked at elsewhere, or none:
- weapon upgrade lines showed another item's numbers;
- armor upgrade lines (protection, radiation) could crash the game
  (`attempt to perform arithmetic on local 'value' (a string value)`);
- durability upgrade lines could crash the game
  (`attempt to perform arithmetic on global 'durability_increase'`).

With the patch, its stat lines use the item in the technician window. A missing item shows 0 instead of crashing.
It doesn't replace any file of that mod: it wraps its stat functions.

## Installation (Mod Organizer 2)

1. Install the zip from [Releases](https://github.com/expand0501/better-upgrade-tooltips-patch/releases) as a new
   mod and enable it. Load order doesn't matter.
2. Needs Better Upgrade Tooltips (without it, nothing happens) and technicians that install upgrades, for
   example [Technician Repairs](https://github.com/expand0501/technician-repairs).

No MCM settings. Safe to install or remove mid-playthrough.

## Bug reports

Open an issue with the newest `xray_*.log` (lines with `[BUTPatch]`).

---

# Better Upgrade Tooltips Patch (RU)

Патч для [Better Upgrade Tooltips](https://github.com/Verdatim25/Better-Upgrade-Tooltips-For-Stalker-GAMMA)
от Verdatim25 (версия, которую ставит G.A.M.M.A., или v1.1.1). У техника этот мод брал для характеристик улучшений не тот предмет (последний из верстака или
подсказки), а подсказки улучшений брони и прочности могли вызвать вылет. С патчем он берёт предмет из окна техника, а
ненайденный предмет даёт 0 вместо вылета. Установка: zip из
[Releases](https://github.com/expand0501/better-upgrade-tooltips-patch/releases) как новый мод в MO2. Нужны
Better Upgrade Tooltips и техники, которые ставят улучшения (например
[Technician Repairs](https://github.com/expand0501/technician-repairs)). Настроек MCM нет.

## License

[CC BY-NC-SA 4.0](LICENSE). Better Upgrade Tooltips belongs to Verdatim25.
