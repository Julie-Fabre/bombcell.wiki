If you wish to manually curate you units with [phy](https://phy.readthedocs.io/en/latest/), bombcell can assist you by displaying quality metrics for each unit in phy's ClusterView view. This is automatic, and does not require any modifications to phy. 

To enable this, simply set `param.saveAsTSV` to 1. Bombcell will then save a tsv file per quality metric in the `param.ephysKilosortPath` path. This needs to be the same path as where all your kilosort output paths are saved. Note that this just loads pre-calculated metrics, so any units you split or merge will not have quality metrics displayed. 

![image](https://github.com/Julie-Fabre/bombcell/assets/29582008/42dd14ce-1d07-4743-8a34-d7604edc5c99)

All the columns can get crowded. We recommend removing some of phy's default ones if you don't use them (for instance, maybe you don't use some of these: amp, sh, ch, ContamPct, KSlabel). To do this, you can take a look at the phyPlugins [here]() - in particular the plugin `removeColumnsPlugin`. 