Welcome to the NCEP sea ice concentration wiki!

* [TN 120](http://polar.ncep.noaa.gov/mmab/papers/tn120) -- original document, 1996
* [TN 321](http://polar.ncep.noaa.gov/mmab/papers/tn321) -- evolution 1996-2012
* cfsv2 ice
* [TN 282](https://zenodo.org/records/7245178) -- a posteriori filtering, 2009
* [TN 301](https://zenodo.org/records/8200637) -- reconciling land masks and coastlines, 2012
* [in progress]-- evolution 2012-2024

[[v4.6.0]]

[[misc-references]]

[[inputs]]
* Fixed
  * Land mask
  * _a posteriori filter_
  * daily climatology
* NRT Observations
  * SSMI (until 20NN, when instrument on DMSP F-15 failed)
  * SSMI-S (from 20NN to present) on F-17 and F-18
  * AMSR-e (20NN to 201NN)
  * AMSR2 (from 201NN to present)
  * SST (used for filtering bogus ice)
  * AVHRR (20NN to present, used for filtering bogus ice)
  * IMS mask (2024? to future -- also used for filtering bogus ice; 20NN to 2024? -- used when area has not been observed for too long to use (mask = 1) climatological ice concentration or zero (mask = 0) ice concentration

