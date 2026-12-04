# Better Upgrade Tooltips Patch by Expand

Goal: make Better Upgrade Tooltips v1.1.1 by Verdatim25 (GitHub `Verdatim25/Better-Upgrade-Tooltips-For-Stalker-GAMMA`,
release `butv1.1.1`; not in base GAMMA, not installed in profile `Claude Test`) work at technicians. Split out of
Technician Repairs 1.2.0's FOMOD option at Expand's request (2026-12-04, Technician Repairs 1.3.0). Plain zip. Shipped
readmes: `src/README_EN.txt`, `src/README_RU.txt` (cp1251). Log tag `[BUTPatch]`. No MCM (nothing to set), no strings.

## How it works (verified in the v1.1.1 code)
- That mod keeps file-local `selected_obj_id`/`selected_obj_section`, set only in
  `ui_workshop.UIWorkshopUpgrade.On_CC_Mouse1` and `ui_itm_details.UIItemSheet.Reset`. Its
  `inventory_upgrades.property_functor_a` calls stat functions by name:
  `better_upgrade_tooltips[functor](change, selected_obj_section or "wpn_pm", selected_obj_id) or ""`, then
  `math.ceil(10*value)`. The armor functions return nil for a missing item -> `10*""` crash.
- The technician screen is `ui_inventory.UIInventory` in repair mode, which sets neither variable.
- `better_upgrade_tooltips_patch.script` wraps the 9 functions that take (change, sec, id), in `on_game_start`, once:
  while `ui_inventory.GUI` is shown in mode `repair` with `GUI.upgr.id`, they get that item's section and id; a nil
  result becomes 0. No dependency on Technician Repairs (also works with other mods that open repair mode).
- Cost: tooltip text is rebuilt only when the hovered upgrade changes (`UIInfoUpgr:Update`), a few lookups per line.

## Open items
- Not tested in game (Technician Repairs 1.2.0 shipped the same code untested).
- A newer Better Upgrade Tooltips may rename the functions: the patch logs each missing one.
