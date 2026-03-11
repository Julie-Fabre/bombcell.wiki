### Maximizing data quality

#### Grounding and referencing

Use either a ground wire plus reference wire from the probe to the mouse, or a ground wire plus the probe's internal reference (note: internal referencing works poorly on 3A probes).

#### Removing artifacts: common average referencing (CAR)

CAR is a noise-reduction step applied across channels. At each timepoint, the mean signal across all channels is computed and subtracted from every individual channel. The logic is that genuine neural signals — spikes — are spatially local, appearing on at most a few neighboring electrodes. Noise sources like electrical interference, motion artifacts, and slow drift tend to appear simultaneously across many or all channels. Subtracting the cross-channel mean therefore removes shared noise while leaving spike signals intact.
For CAR to work correctly, the channels must first be temporally aligned. Analog-to-digital conversion on the probe base happens in batches of channels, meaning different channel groups are sampled at slightly different times. These offsets are small but not negligible at spike timescales: averaging across misaligned channels produces a smeared estimate of the shared noise, and subtracting it introduces artifacts rather than removing them.

The recommended workflow is therefore: (1) use [CatGT](https://billkarsh.github.io/SpikeGLX/#catgt) ([details here](https://billkarsh.github.io/SpikeGLX/help/catgt_tshift/catgt_tshift)) to temporally align your channels and apply CAR, saving the resulting aligned, CAR'd file. (2) Pass this file into both Kilosort and Bombcell. Kilosort applies its own CAR internally but does not perform alignment and does not save the CAR'd data — so the aligned, CAR'd file from CatGT is what Bombcell requires for raw unit extraction.

#### Spike detection

Inspect your raw data alongside Kilosort's detected spikes to check whether detection looks complete. If spikes are being missed, lower Kilosort's detection thresholds.