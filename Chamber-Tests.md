For discussion and motivation, cf. [known issues](https://github.com/miniDT/miniDT/wiki/Known-issues)

### Tests to be done

* Replace the yamaichi cable on the rightmost connector(s) of Ch3  (ie fourth chamber, on the top) and take a new run; this is expected to solve dead cell Ch3L4W15. 

* Are additional mezzanines available? If so, try replacing the mezzanine on Virtex 1 (marked "SWAP 45-46, 47-48") and take some runs; if no other problems appear this would solve the channel swap in Ch3, 12th column

* Take some runs with chambers 5 and 6 so that we can check for issues (dead cells, disconnected HVs)
   * May be a good idea to go directly to a 6-chamber setup if OBDTs become available, but if that takes too long


### Repairs
To be kept in mind for whenever we have need/chance to open chambers:
* Ch0 dead channels: 
   * L2 W10, W14
   * L3 W4, W8, W9,
   * L4 W3, W13
<br/>is any of these recoverable by e.g. replacing the wire? 
<br/>Can we make a list of issues (disconnected HV due to noise ecc) for all probematic cells in this chamber?
* Ch3, L1, W4-5: the I-beam among these cells is disconnected - to be fixed


