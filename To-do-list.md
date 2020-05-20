# SW developments
## Implement new internal trigger
* Already done locally; to be committed?
* Option to refine trigger with 3-par fit?

## Configuration file specified at command line
Must include:
* type of trigger
* Calibrations
* channel remapping (eg to correct for channel swaps, that may be different in different runs)
* Other processing options?
* Geometry: 3D placement of chambers in global R.F. Possibly specified in a separate file?

## Global (3D) track fit

# Studies and tools
## Monitoring tools
* Script to check for dead channels + comparison to known list, to monitor for [transient dead channels](https://github.com/miniDT/miniDT/wiki/Known-issues#dead-channels).
Starting point: occupancy per cell; possibly for triggered events to decouple from noise (although internal trigger may create artifacts, eg. for swapped channels)
* Segment occupancy vs local x: to monitor problems like [channel swaps](https://github.com/miniDT/miniDT/wiki/Known-issues#mezzanine-channel-swap) and [disconnected HVs](https://github.com/miniDT/miniDT/wiki/Known-issues#disconnetted-i-beam-hvs)

## Efficiency of internal trigger w.r.t. scintillators
* Requires new dedicated run with external trigger



