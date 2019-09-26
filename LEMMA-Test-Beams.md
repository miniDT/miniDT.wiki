# LEMMA TB: Documentation for DT anslysis

### References
* [TB Logbook and run list](https://sites.google.com/site/lemmatestbeam2018/home/run-list)
* Alignment analysis from survey: [August18](https://www.dropbox.com/s/6zdel0aog8gtiia/DTAlignment-August.pdf?dl=0) - [September18](https://www.dropbox.com/s/3a8e0wvc337z2gq/DTAlignment-September.pdf?dl=0)
* Geometry Survey reports: [August18](https://edms.cern.ch/document/2014934) - [September18 - with schematics of reference frames](https://edms.cern.ch/document/2027665/1)

### Presentations
* [27 Jul 18 - Marco - Status of chamber production](https://agenda.infn.it/event/16246/contributions/33305/)
* [7 Sept 18 - Jacopo - first look at DT in August TB ](https://agenda.infn.it/event/16366/contributions/33757/)
* [26 Oct 18 - Nazar - trigger timing and efficiency](https://agenda.infn.it/event/17198/contributions/35861/)
* [30 Nov 18 - Nazar - Offline event search, meantimer, mltiple hits](https://agenda.infn.it/event/17431/contributions/36922/)
* [18 Jan 2019 - Nazar - Trigger Efficiency esitimation ](https://agenda.infn.it/event/17892/contributions/83524/)


## August 2018
Notes:
* From the trigger system: 4 trigger signals (LEMMA1-4)  + 16-bit event number
   * Word assignment: 
      * (0,129) -> LEMMA1
      * (0,130) -> LEMMA2
      * (1,129) -> LEMMA3 
      * (1,130) -> LEMMA4
      * 16-bit event number word: (1,138), (1,137), (0,138), (0,137) (most to least significant)
      * (1,139) (internal trigger) is also stored, but ignored during analysis
   * LEMMA3 is used for synchronization (reference for computing the drift time)
   * LEMMA1 and LEMMA2 were not connected properly (by looking at pictures of the connector; also cf. [[Nazar, slide 4](https://agenda.infn.it/event/17198/contributions/35861/attachments/25083/28633/2018_10_26_bartosik_v1.pdf)])
   * Event number acquired as 4 separate 4-bit words, interpreted offline.
* Event number bits #2,3 of (1,138) were swapped - fixed after run 309. Bits #1,2 of (0,138) are also swapped but were not fixed in HW
* Event number words were zero-suppressed due to a bug in firmware. 
   * Easy fix: missing words are assumed to be zeros in the offline analysis.
* In ~0.3% of events, one of the 4 event number words appears to be lost (even if non-zero), **for unknown reasons (???)**
   * These events are identified and discarded since the event number cannot (in general) be recovered 
* Likewise, LEMMA3 signal missing in ~0.4% of events, also **for unknown reasons (???)**
   * Discarded as well (no sync possible, maybe could use one of the other signals instead?)


Full list of good runs:
* mu+: 258 259 260 261 262 263
* e+: 331 332 333 334 335 336 337 338 339 340 343 344 345 346 347 348 349 351 352 353

Magnetic field: BL=1.7476*2 Tm for a current of 580A

Annotated:

| Runs | comments | 
|------|---------|
| 258 | mu+ 22 GeV |
| 259-260 | mu+ 22 GeV; **reversed B** |
| 261 | mu+ 18 GeV **I=-850A** |
| 262 | mu+ 18 GeV; **I=+850A**; energy might have changed during run|
| 263 | mu+ 22 GeV |
|     | _runs inbetween for various tests, with/without target_ |
| _since run 309_ | _Corrected swap of bits #2,3 of (1,138) in HW_ |
| _since run 311_ | _Masked last column of chamber 2 to reduce rate_  |
| 331,332 | e+ 45 GeV, full trigger | 
| since 333 | scintillator "la paletta" moved towards the beam |
| 333- 345 | e+ 45 GeV |
| 346 | last 4' to be discarded (magnet fail) |
| 353 | e+ 46.5 GeV | 


<br>
<br>

## September 2018 
Notes:
* Compared to August TB:
   * Zero-suppression of trigger words was fixed.
   * LEMMA1-3 triggers and event number words are no longer occasionally missing (cfr. August) [[Nazar, slide 4](https://agenda.infn.it/event/17198/contributions/35861/attachments/25083/28633/2018_10_26_bartosik_v1.pdf)]
* Jitter between LEMMA1,2,3 signals: 1 TDC count. Overall jitter of the trigger is ~3ns according to Erik)

Full list of good runs:
* mu+: 453 454 456 457 460 461 462 463 465 466 467
* e+: 501 502 503 505 506 507 508 509 510 511 512 513 516 519 520 523 524 525 526 528 529 530 531 532 533

Magnetic field: BL=2.01*2 Tm for 830 A (note: different magnet wrt August)

Annotations:

| Runs | comments | 
|------|---------|
| 453 | mu+ **22 GeV**, S1; **reversed B** |
| 454 | mu+ 22 GeV, **S1+Jura+JP**; **reversed B** |
| 456 | mu+ 22 GeV, **S1+Jura+JP** |
| 457 | mu+ **22 GeV**, S1 |
| 460-462 | mu+ **26 GeV**, S1 |
| 463 | mu+ **26 GeV**, S1; **reversed B** |
| 465 | mu+ **32 GeV**, S1; **reversed B** |
| 466 | mu+ **32 GeV**, S1 |
| 467 | mu+ **30 GeV**, S1 |
| _468-486_ | _positron calibration runs_ |
| _489-500_ | _tests_ |
| 501-508 | e+ 45 GeV, Be. Note: different trigger for 505, or typo? |
| 509-511 | e+ 49 GeV, Be |
| 512-516 | e+ 46.5 GeV, Be |
| 519-525 | e+ 45 GeV, C6cm | 
| 526 | S1+J+PJ - **trigger test ("S1+J+PJ")** | 
| 528-529 | e+ 45 GeV, C2cm, reverted to previous trigger|
| 530 | e+ 45 GeV, C2cm, increased scint HV to 1600 | 
| 531-533 | e+ 45 GeV, C2cm, increased scint HV to 1700 | 



