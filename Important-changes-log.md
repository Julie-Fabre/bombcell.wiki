:rocket: Here's a log of important changes in bombcell:

- :bookmark: 2023/07/21: Bombcell version 1 released! [10.5281/zenodo.8172821](https://doi.org/10.5281/zenodo.8172821)

- :goal_net: 2023/07/06: Updated SNR calculation. Previously was using largest peak rather largest absolute value - thanks @LaurenzMuessig !

- :broom: 2023/06/23: Added un-whitening step to templates - thanks @petersaj !

- :sparkles: 2023/05/30: New bombcell quality metric parameter `param.extractRaw` to extract or not raw waveforms. This is currently one of bombcell's most time consuming steps. Note that if this option is disabled, you will not compute each units' rawAmplitude or each units' signal-to-noise ratio. 

- :bug: 2023/05/20: Updated the scaling factor for open-ephys recorded data