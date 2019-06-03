
### Input file format:<br>
HEAD,FPGA,TDC_CHANNEL,ORBIT_CNT,BX_COUNTER,TDC_MEAS                                                                          

TDC_CHANNEL for actual TDCs are 1-128: (see [DAQ info](https://docs.google.com/document/d/1NVf-md4wWbzJiuXBUGNGjXEyVKH1HYy9dnekqHxCBdQ/edit) for details). <br>
Additional 8 trigger channels 131-138 (???)
   * 139 : internal meantimer trigger; TDC is 0 (=identification of the BX)
   * (0,129),(0,130), (1,129), (1,130): external triggers (LEMMA1 to LEMMA4 in 2018 TBs)
   * (1,138), (1,137), (0,138), (0,137): 16-bit event number in 2018 LEMMA TB (most to least significant nibbles)

### Selection of trigger modes 
1. vs. external trigger, with configurable bit
   * e.g. (1,129) as in TBs; (0|1, 139) (internal trigger)
1. triggerless (event search with offline meantimer)
