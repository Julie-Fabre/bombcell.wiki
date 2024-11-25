<img src="https://github.com/user-attachments/assets/c0a2ea76-68a7-45ff-9eea-eb7e4e0e2b6d" align="left" width=60% vspace="10" hspace="-10" >
</br>


## Bombcell GUI overview

Plot a GUI to flip through the quality metrics for each cell with the function `bc.viz.unitQualityGUI_synced` Eg:

```MATLAB
    bc.viz.unitQualityGUI_synced(memMapData, ephysData, qMetrics, param, probeLocation, unitType, plotRaw)
```

This commands brings up to synced windows:
- One window will display histograms of all unit distributions, with a small vertical black line showing where the current unit lies in the distribution. The colored lines at the bottom indicate how the units are classified based on the metric: red for noise, blue for non-somatic, green for good and orange for MUA. This can be useful to see which parameters you might want to tweak. 

- The other unit displays all waveform and spike properties and quality metrics for the current unit. 
Toggle units by using the <kbd>→</kbd> and <kbd>←</kbd> keys. Pressing <kbd>g</kbd>, <kbd>m</kbd>, <kbd>n</kbd> brings you to the next good, multi-unit or noise unit, respectively.
Press <kbd>u</kbd> to select a particular unit. Navigate in time through the raw data to see this units' individual spikes with the <kbd>↑</kbd> and <kbd>↓</kbd> keys.

</br>



## Bombcell GUI views



- Unit location view

    This view plots the depth of each unit on the probe in y, and it's log-normalized firing rate in x. Single units are plotted in green, multi-units in indigo and noise in red. The current unit is plotted larger and circled in black.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_location.png" height=20% >
    

- Template waveform view

    This view plots the template waveforms for the current unit. The maximum waveform is in blue, and detected peaks are overlaid.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_tempwv.png" width=20% >

- Raw waveform view

    This view plots the mean raw waveforms for the current unit. The maximum waveform is in blue, and detected peaks are overlaid.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_rawWv.png" width=30% height=30%>


- ACG view

    This view plots the auto-correlogram (ACG) for the current unit. The horizontal red line indicates the ACG asymptote, which corresponds to the unit's firing rate. The vertical red line plot the refractory period location.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_acg.png" width=30% height=30%>


- ISI view

    This view plots the inter-spike-intervals (ISI) for the current unit. The vertical red line plot the refractory period location.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_isi.png" width=30% height=30%>

- Isolation distance view

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_isoD.png" width=30% height=30%>

- Raw waveform view

    Plots the raw data in black, with detected spikes for this unit in blue.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_raw.png" width=40% height=40%>

- Amplitude view

    This view plots the scaling factor applied to each spike by kilosort in black. Spikes currently displayed in the raw data view are shown in blue, and spikes that have an ISI < refractory period threshold are shown in purple.

    <img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_ampli.png" width=60% height=60%>
