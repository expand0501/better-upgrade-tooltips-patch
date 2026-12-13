Better Upgrade Tooltips Patch 1.1.0 by Expand
For S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

WHAT IT DOES
Fixes "Better Upgrade Tooltips" by Verdatim25 at technicians.
That mod reads the item for its upgrade stat lines only from the workbench and from item tooltips. In the
technician's upgrade window it used the last item you looked at elsewhere, or none:
- weapon upgrade lines showed another item's numbers,
- armor upgrade lines (protection, radiation) could crash the game
  ("attempt to perform arithmetic on local 'value' (a string value)"),
- durability upgrade lines could crash the game
  ("attempt to perform arithmetic on global 'durability_increase'").
With this patch its stat lines use the item in the technician window. If the item can't be found at all,
the line shows 0 instead of crashing (also at the workbench).

REQUIREMENTS
- Better Upgrade Tooltips by Verdatim25: the version G.A.M.M.A. installs, or v1.1.1 (without it this patch does nothing).
- Technicians that install upgrades: for example "Technician Repairs by Expand" (G.A.M.M.A. turns technician
  upgrades off).
- No MCM settings.

INSTALLATION (MO2)
Install this archive with MO2 and enable it. Load order doesn't matter. Safe to install or remove
mid-playthrough: it saves nothing and only changes tooltip numbers.

HISTORY
1.1.0 - supports the Better Upgrade Tooltips version G.A.M.M.A. installs; fixes the durability upgrade crash
1.0.0 - first release (was an installer option of Technician Repairs 1.2.0)
