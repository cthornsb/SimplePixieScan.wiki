# SimpleScan Wiki

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: September 11, 2019

## Author

- Cory R Thornsberry

## Overview

SimpleScan originated as a simplified online/offline analysis package for decoding low level Pixie-16 binary data files, written by [Poll2](https://github.com/pixie16/paass), into higher level physics variables which are stored in [ROOT](https://root.cern.ch) TTrees. 

SimpleScan is a data pre-processor and will process Pixie-16 events by
* Packaging the events into a *raw event* based on their system clock timestamp
* Perform high-resolution timing analysis on digitizer traces and compute the integral (if present)
* Send each event to a specific type of processor, based on the user's channel map
* Output analyzed variables to output TTree (time, pulse integral, etc)

By default, SimpleScan requires at least one channel will be defined as the *start* detector in the user's channel map. Running the scan with this type of setup is referred to as *triggered* mode and will encompass the majority of Pixie experiments. When running in this mode, a channel's time is computed by subtracting its trigger time from that of the start signal. It is also possible, however, to process data taken without a start detector. In these cases, a channel's time is simply equal to its trigger time.

SimpleScan operates on input data events on a channel-by-channel basis. Detectors may either be single-sided (having one channel per detector, i.e. *doubles*) or dual-sided (having two channels per detector, i.e. *triples*). Because of this, it knows nothing about complex detector types. This is fine for simple detector types, but higher level analyzers must be used for more complex detectors (e.g. bars, PSPMTs, etc). These analyzers are included with SimpleScan and are covered in other parts of this wiki.

## Getting Started

* How to [install SimpleScan](https://github.com/cthornsb/SimplePixieScan/wiki/Installation)
* How to [run the scan](https://github.com/cthornsb/SimplePixieScan/wiki/Getting-Started)

## Advanced

* SimpleScan includes online diagnostic histograms which may be viewed in real time. For more information, see
  [Running the scan in online analysis mode](https://github.com/cthornsb/SimplePixieScan/wiki/Online-Mode)
* Simplescan may [attach to Poll2's shared memory (shm) output](https://github.com/cthornsb/SimplePixieScan/wiki/Shared-Memory) for online analysis
* A PSPMT processor is included for position-sensitive PMT detector types
* A bar-detector processor is included for dual-sided detector types
* Many other tools and analyzers are included for performing high-level physics analysis
