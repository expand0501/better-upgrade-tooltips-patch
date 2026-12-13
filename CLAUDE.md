# Better Upgrade Tooltips Patch by Expand

Goal: make Better Upgrade Tooltips by Verdatim25 (GitHub `Verdatim25/Better-Upgrade-Tooltips-For-Stalker-GAMMA`) work at
technicians. Supported: the `gamma` branch (in the current upstream GAMMA `main` and `dev2` mod lists; checked at
commit c314203b, 2026-10-30; not yet in the local `reference\` mirrors, not installed in profile `Claude Test`) and
release `butv1.1.1`. Split out of
Technician Repairs 1.2.0's FOMOD option at Expand's request (2026-12-04, Technician Repairs 1.3.0). Plain zip. Shipped
readmes: `src/README_EN.txt`, `src/README_RU.txt` (cp1251). Log tag `[BUTPatch]`. No MCM (nothing to set), no strings.

## How it works (verified in both versions' code)
- Its `inventory_upgrades.property_functor_a` calls stat functions by name with `selected_obj_section`/`_id`, set only
  from the workbench and item tooltips: script globals on `gamma`, file locals on v1.1.1. Armor functions return nil
  for a missing item -> `10*nil` / `10*""` crash.
- `gamma` `durability_upgrade_to_condition_loss` sets `durability_increase` only when the item is found -> nil
  arithmetic crash (user report, 2026-12-13).
- The technician screen is `ui_inventory.UIInventory` in repair mode, which sets neither variable.
- `better_upgrade_tooltips_patch.script` wraps the 9 functions that take (change, sec, id), in `on_game_start`, once:
  while `ui_inventory.GUI` is shown in mode `repair` with `GUI.upgr.id`, they get that item's section and id; a nil
  result becomes 0. It also wraps `inventory_upgrades.property_functor_a`: sets `durability_increase = 0` and, at a
  technician, the two globals (`gamma` reads them outside the 9 functions too). No dependency on Technician Repairs (also works with other mods that open repair mode).
- Cost: tooltip text is rebuilt only when the hovered upgrade changes (`UIInfoUpgr:Update`), a few lookups per line.

## Open items
- 1.1.0 confirmed in game by Expand (2026-12-13).
- A newer Better Upgrade Tooltips may rename the functions: the patch logs each missing one.
