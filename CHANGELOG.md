# Changelog - Better Upgrade Tooltips Patch by Expand

- 1.1.0 (2026-12-13): support for the "gamma" branch of Better Upgrade Tooltips, which G.A.M.M.A. installs now.
  Fixes the crash when hovering a durability upgrade at a technician (`attempt to perform arithmetic on global
  'durability_increase' (a nil value)`). That version's "final" values and installed-upgrade check now use the
  item in the technician window too. v1.1.1 is still supported.
- 1.0.0 (2026-12-04): first release. Patch for Better Upgrade Tooltips v1.1.1 by Verdatim25: its upgrade stat
  functions get the item in the technician window (they used the last item seen at the workbench or in a tooltip),
  and a missing item gives 0 instead of a crash on armor upgrade tooltips. Same code as the installer option of
  Technician Repairs 1.2.0, now its own mod.
