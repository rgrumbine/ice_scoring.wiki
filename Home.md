Welcome to the ice_scoring wiki!

[[CICE demonstration]]

Generalized [[gross checks]] -- little specialization to sea ice. See wiki page for more, including ocean values.

Parameters focused on so far, other fields or metrics as needed/desired/relevant:

* [[Sea Ice Concentration]]
  * Contingency Table, conditional on critical concentration -- Threat Score, Bias, %correct, ...
  * Plotted by contingency_plots.py (python3 w. matplotlib)
  * Persistence
* [[Ice Edge]]
  * v. IMS via NRL/CMC method
  * v. IMS via Hausdorff
  * Integrated Ice Edge Error (Goessling, 20NNN)
* [[Sea Ice Integrals]] (area, extent)
  * v. NSIDC--0051
  * v. OSI-SAF
  * v. NCEP
* [[Sea Ice Thickness]]
  * v. Cryosat-2
* [[Sea Ice Drift]] (Cumulative)
  * [IABP](https://iabp.apl.washington.edu/data.html) 'C' files as verification
  * IFREMER ice drift (legacy observations) as verification

[[Fixed fields]] (saved separately as they're binary) 
* Hera: /scratch2/NCEPDEV/climate/rgdev/mmablib/ice_scoring/fix
* Orion: /home/rgrumbin/rgdev/verification_data
* Mars/Venus: /u/Robert.Grumbine/para/mmablib/ice_scoring/fix
