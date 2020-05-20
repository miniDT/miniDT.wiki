## Dead channels

See plots here http://amapane.web.cern.ch/amapane/miniDT/Occupancy/

* Ch0
   * L2 W10, W14
   * L3 W4, W8, W9,
   * L4 W3, W13
* Ch3
   * L4, W15 

_Can these be related to disconnected HVs during initial testing, do we have a list or log?_<br/>
_Is any of these recoverable (eg. replace wires), esp. in Ch0?_

### "Transient" dead channels
(Note: in August TB, last column of chamber 2 was masked, cf [log](https://sites.google.com/site/lemmatestbeam2018)/home/dt-logbook?authuser=0).

* Ch1 
   * L2 W1 in runs 331, 332, OK in September18 TB (453-457); again in LNL (617-619)
* Ch2 
   * L1 W3 in runs 331, 332; OK in September18 TB (453-457); again in LNL (617-618); partially efficient in 619?

_Could be due to problems with connectors/mezzanines?_<br/>
Action: put in place a script to automatically find dead channels and compare to the list of permanent ones.


## Mezzanine channel swap
* In LNL runs (617-763), in Ch1, there is a swap in the 12th column: L1<->L2 and L3<->L4 (hardware channels 45 to 48)
These corresponds to Virtex0, mezzanine 1, connector K2.
* In August TB no such swap was visible.
* In September TB the swap appeared in chamber 3. This is consistent with the suspect mezzanine being moved to Virtex1, mezzanine 1.
* Run 764: Tried to swap cables of chamber 1 with those of ch 3 on the chamber side: the problem appears in the same channels, hence it cannot be due to chambers or cables
* Run 766: Tried to swap mezzanine 1 between the two Virtex. Now the problem appears in chamber 3 -> the problem is indeed the mezzanine

**The problematic mezzanine is currently on Virtex 1 and marked "SWAP 45-46, 47-48" -> hence the swap is now on Chamber 3!**

_For monitoring: monitor the distribution of segment local x; channel swaps appear as a ~cell-wide hole_
 


## Disconnetted I-beam HVs 
* Ch3, L1, W4-5: HV to I between these cells (TBC), cf these plots: <br/>
http://amapane.web.cern.ch/amapane/miniDT/Occupancy/Occ_Run000261_wide.png <br/>
http://amapane.web.cern.ch/amapane/miniDT/Segments/SegPos_Run000261_wide.png <br/>
http://amapane.web.cern.ch/amapane/miniDT/Segments/SegPos_Run000453_wide.png <br/>
and also the time boxes:
 ![](http://amapane.web.cern.ch/amapane/miniDT/Ch3_L1_W4-5.png)

_For monitoring: use distribution of segment local x; problems appears as a thin gap. Also visible in time boxes, but harder to spot._ 
 

## "sparks"
Events with hits in all channels, with low drift times in events with external trigger -> apparently a signal is induced on all channels, including trigger ones?
cf. [slide 10 of this presentation](https://www.dropbox.com/s/cnd5h763oqiqonf/190624-HitMult.pdf?dl=0).
