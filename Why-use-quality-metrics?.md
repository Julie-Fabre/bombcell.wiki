Advances in silicon manufacturing technology have led to high-throughput devices (“Neuropixels”) that now allow us to record hundreds of neurons simultaneously. These new methods generate unprecedented amounts of data, and thus new software methods are needed to process this data. In particular, because we are recording the activity (“spikes”) of hundreds of neurons at the same time, we need to group together spikes that are similar; they are likely to come from the same neuron. Novel automated methods have been developed to do so, but the output of these methods is not perfect and it requires manual assessment to fine-tune the results and get rid of artifacts. 

This manual curation:
- is laborious and slow (typically requires several hours per dataset) 
- is hard to standardize and reproduce: different manual curators typically have vastly different assessments, and the even same manual curator can make different curation choices on the same dataset!
- needs to be done all over again if any settings change, a new spike sorting algorithm comes out. 

Additionally, using automatic quality metrics allows us to easily vary curation parameters and see how they affect our scientific results, for instance by plotting the quantity we are measuring as a function of each quality metric (see [Fig. 2 Harris et al., Nat. Neuro, 2016](https://www.nature.com/articles/nn.4365/figures/2)).