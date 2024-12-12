Here's a roadmap of things we are currently (or will soon) be working on. Feel free to reach out if you want to help with any of this! 

Currently in progress: 
- [ ] Making bombcell run on MATLAB online 
- [ ] Curate a set of threshold settings that people are using in different brain regions
- [ ] Implement mad_ratio from: https://www.biorxiv.org/content/10.1101/2024.12.04.626805v1  
- [ ] Python version finish: clean up scripts 

Future: 
- [ ] Better time chunk control: for perc. mssing and RPV. Also extend to presence ratio. Save time series for drift too
- [ ] Implement IBL's sliding RPV window
- [ ] Documentation: 
   - [ ] add more interactive (widgets) tutorial
   - [ ] add guide on using different probes / recording software
   - [ ] add presentation resources 
   - [ ] add guide on how to use your own extracted waveform
   - [ ] add cerebellum guide
- [ ] Align mean raw waveforms to each other 
- [ ] Automatically save global output plots for later viewing 
- [ ] Simple, minimal input function to to check recordings (get outputs, global plots, ...). Only input should be folder path. 
- [ ] Waveform-based metrics: compute on several channels around the peak channel, then choose optimal values. 
- [ ] Better integration with UnitMatch
- [ ] Splitting options (using HBDBSCAN?)
- [ ] GUI refactoring using datoviz. Will resolve rounding errors with phy, integrate duplicate spikes directly. 
- [ ] Benchmarking
