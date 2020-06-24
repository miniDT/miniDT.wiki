## Dead channels

See plots here http://amapane.web.cern.ch/amapane/miniDT/Occupancy/

These appear to be permanently dead:
* Ch0
   * L2 W10, W14
   * L3 W4, W8, W9,
   * L4 W3, W13

_Can these be related to disconnected HVs during initial testing, do we have a list or log?_<br/>
_Is any of these recoverable (eg. replace wires), esp. in Ch0?_

### "Transient" dead channels
(Note: in August TB, last column of chamber 2 was masked, cf [log](https://sites.google.com/site/lemmatestbeam2018/home/dt-logbook?authuser=0).

| Channel                         | Ch1L2W1 | Ch1L4W15 | Ch2L1W3 | Ch2L2W4 | Ch2L4W4 | Ch3L4W15| 
|---------------------------------|:-------:|:--------:|:-------:|:-------:|:-------:|:-------:|
| Aug TB (331-339)                |    X    |    -     |    X    |    -    |    -    |    X    |
| Sept18 TB (453-467)             |    -    |    -     |   -     |    -    |    -    |    X    |
| LNL 617-618                     |    X    |    -     | few hits|    -    |    X    |    X    |
| LNL 619                         |    X    |    -     | few hits|    -    | few hits|    X    |
| LNL 761                         |    -    |    -     |    -    |    X    |    X(2) |    X    | 
| LNL 763                         |    -    |    -     |    -    |    X    |    -    |    X    | 
| LNL 764 (swapped cables ch1<->3)|    -    |    X(1)  |    -    |    X    |    -    |    -    |
| LNL 766 (swapped mezzanines)    |    -    |    -     |    -    |    X    | few hits|    X    |
| LNL 900 (3)                     |   X(3)  |    -     |    -    |    -    |    -    |    X    |

Some observations: 
* (1) Ch3L4W15 moved to Ch1L4W15 when cable was swapped -> it is likely a cable problem.
**TRY REPLACing THE YAMAICHI CABLE ON THE RIGHTMOST CONNECTOR OF Ch3 (ie fourth chamber, on the top)**
* No effect with mezzanine swap -> problem is not due to mezzanines
* (2) Run 763 was taken immediately after 761; the only difference was moving the scintillators. Ch2L4W4 re-started working. It seems to be only partially working in 766. Could it be some false contact on the chamber? We should try swapping cables for Ch2 and 0.
* (3) internal trigger. Ch0 and Ch1 have been swapped at some point around run 800 (cf. [this document](https://docs.google.com/document/d/1Gs_ERhHFxQnFZcFvuTtvFoi62QGpYUzrPodWLF9XKuA/edit)) so the dead Ch1L2W1 appears in Ch0 and all deads of Ch0 in Ch1
Very few hits in the last column of Ch2: it is not covered by trigger? 
Also, Ch2L2W4 apparently restarted working - Could it be some false contact on the chamber?

<br/>
Monitoring: script to automatically find dead channels and compare to the list of permanent ones.


## Mezzanine channel swap
Analysis: cf. [slide 12-23 of this presentation](https://www.dropbox.com/s/x91k01fhmrpd4wz/190801-LNLRuns.pdf?dl=0)

* In LNL runs (617-763), in Ch1, there is a swap in the 12th column: L1<->L2 and L3<->L4 (hardware channels 45 to 48)
These corresponds to Virtex0, mezzanine 1, connector K2.
* In August TB no such swap was visible.
* In September TB the swap appeared in chamber 3. This is consistent with the suspect mezzanine being moved to Virtex1, mezzanine 1.
* Run 764: Tried to swap cables of chamber 1 with those of ch 3 on the chamber side: the problem appears in the same channels, hence it cannot be due to chambers or cables
* Run 766: Tried to swap mezzanine 1 between the two Virtex. Now the problem appears in chamber 3 -> the problem is indeed the mezzanine
**The problematic mezzanine is currently on Virtex 1 and marked "SWAP 45-46, 47-48" -> hence the swap is now on Chamber 3!**
* Run 900: Problem still present in Ch3

_For monitoring: monitor the distribution of segment local x; channel swaps appear as a ~1.5 cell-wide hole_ for 4/4hits segments, or two half-cell holes separated by half cell for 3/4hits segments, like eg in run 760 (left: original hits; right: after software-swapping L2<->L1 and L3<->L4 in column 12):

<img src="http://www.cern.ch/amapane/miniDT/Occ_nts_Run000766.png" alt="Original" width="300"/>
<img src="http://www.cern.ch/amapane/miniDT/Occ_nts_Run000766_swap.png" alt="Fixed" width="300"/>

## Disconnetted I-beam HVs 
* Ch3, L1, W4-5: HV to I between these cells, can be seen in single-cell time boxes:
 ![](http://amapane.web.cern.ch/amapane/miniDT/Ch3_L1_W4-5.png)

The problem is well visible in Run 261, 453 and (with less stat) 763. 

The problem was spotted looking at hit position distributions: <br/>
http://amapane.web.cern.ch/amapane/miniDT/Occupancy/Occ_Run000261_wide.png <br/>

and segment extrapolation to the scintillator plane:
http://amapane.web.cern.ch/amapane/miniDT/Segments/SegPos_Run000261_wide.png <br/>
http://amapane.web.cern.ch/amapane/miniDT/Segments/SegPos_Run000453_wide.png <br/>

The problem is still visible in Run900, however in this run the time boxes are less smeared and the overall cell occupancy is lower; I think this is because the trigger runs on that chamber, so the cell is less likely to be used to generate triggers.


_For monitoring: either monitor all individual time boxes, or use hit or segment distributions, although it is difficult to spot if statistics is not very large._ 
 

## "sparks"
Events with hits in all channels, with low drift times in events with external trigger -> apparently a signal is induced on all channels, including trigger ones?
cf. [slide 10 of this presentation](https://www.dropbox.com/s/cnd5h763oqiqonf/190624-HitMult.pdf?dl=0).
