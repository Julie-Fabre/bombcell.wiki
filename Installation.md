### Python 
#### To install the latest stable version:
```bash
conda create -n bombcell python=3.11
conda activate bombcell
pip install uv
uv pip install bombcell # you could do `pip install .`, but uv is much quicker!
```
And if you want to reinstall:
```bash
pip uninstall bombcell
uv pip install bombcell
```
#### To install the dev version (with the latest updates): 
```bash
conda create -n bombcell python=3.11
conda activate bombcell
git clone https://github.com/Julie-Fabre/bombcell.git
cd bombcell/py_bombcell
pip install uv
uv pip install -e .
```


### MATLAB

To begin using Bombcell:
- [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the [repository](https://github.com/Julie-Fabre/bombcell/bombcell) and the [dependencies](#Dependencies).
- add bombcell's and the dependancies' folders to [MATLAB's path](https://uk.mathworks.com/help/matlab/ref/pathtool.html).
- in addition, if you want to compute ephys properties, change your working directory to `bombcell\+bc\+ep\+helpers` in matlab and run `mex -O CCGHeart.c` to able to compute fast ACGs, using part of the [FMAToolbox](https://fmatoolbox.sourceforge.net/).

#### Dependencies

- [npy-matlab](https://github.com/kwikteam/npy-matlab), to load .npy data in.
- If you have z-lib compressed ephys data, compressed with [mtscomp](https://github.com/int-brain-lab/mtscomp), you will need the [zmat toolbox](https://uk.mathworks.com/matlabcentral/fileexchange/71434-zmat). More information about compressing ephys data [here](https://www.biorxiv.org/content/biorxiv/early/2023/05/24/2023.05.22.541700.full.pdf?%3Fcollection=). 
- [prettify-matlab](https://github.com/Julie-Fabre/prettify_matlab), to make plots pretty.
- MATLAB toolboxes:
    - Signal Processing Toolbox
    - Image Processing Toolbox
    - Statistics and Machine Learning Toolbox
    - Parallel Computing Toolbox
    - Optimization Toolbox

In addition we would like to acknowledge:
- to compute fast ACGs, we use a function (`CCGHeart.c`) part of the [FMAToolbox](https://fmatoolbox.sourceforge.net/), and it is already included in bombcell.
- to read in spikeGLX meta data, we use a function from Jennifer Colonell's [SpikeGLX_Datafile_Tools](https://github.com/jenniferColonell/SpikeGLX_Datafile_Tools) repository. 

### Requirements 
#### MATLAB
Bombcell requires MATLAB >= 2019a. In previous version, the built-in function `parquetwrite` that bombcell uses does not exist. 

#### Operating system 
Bombcell has been successfully used on Ubuntu (20.04 and 22.04 LTS), Debian (11 "Bullseye" and 12 "Bookworm") and Windows 9, 10 and 11.

#### Recording probes 

Bombcell has been tested with Neuropixels (3A, 1.0, 2.0). It might need a few changes to properly work for other probes. In that case, please create a github issue or email us and we will implement them for you!
 
#### Recording software
Bombcell has been tested with SpikeGLX and OpenEphys. It might need a few changes to properly work for other software. In that case, please create a github issue or email us and we will implement them for you! 

#### Spike-sorter
Bombcell has been tested with Kilosort. It will need changes to properly work for other spike-sorters. In that case, please create a github issue or email us and we will implement them for you! 