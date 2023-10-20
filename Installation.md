### Installing bombcell 

To begin using Bombcell:
- [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the [repository](https://github.com/Julie-Fabre/bombcell/bombcell) and the [dependancies](#Dependancies).
- add bombcell's and the dependancies' folders to [MATLAB's path](https://uk.mathworks.com/help/matlab/ref/pathtool.html).
- in addition, if you want to compute ephys properties, change your working directory to `bombcell\ephysProperties\helpers` in matlab and run `mex -O CCGHeart.c` to able to compute fast ACGs, using part of the [FMAToolbox](https://fmatoolbox.sourceforge.net/).

#### Dependancies

- If you have z-lib compressed ephys data, compressed with [mtscomp](https://github.com/int-brain-lab/mtscomp), you will need the [zmat toolbox](https://uk.mathworks.com/matlabcentral/fileexchange/71434-zmat). More information about compressing ephys data [here](https://www.biorxiv.org/content/biorxiv/early/2023/05/24/2023.05.22.541700.full.pdf?%3Fcollection=). 
- MATLAB toolboxes:
    - Signal Processing Toolbox
    - Image Processing Toolbox
    - Statistics and Machine Learning Toolbox
    - Parallel Computing Toolbox

In addition we would like to acknowledge:
- to compute fast ACGs, we use a function (`CCGHeart.c`) part of the [FMAToolbox](https://fmatoolbox.sourceforge.net/), and it is already included in bombcell.
- the functions to compute distance metrics and signal-to-noise ratio are based on functions in [sortingQuality](https://github.com/cortex-lab/sortingQuality)
- [npy-matlab](https://github.com/kwikteam/npy-matlab) is packaged in bombcell as a subtree, to load .npy data in.
- [prettify-matlab](https://github.com/Julie-Fabre/prettify_matlab) is packaged in bombcell as a subtree, to make plots pretty.
  

### Requirements 

Bombcell has been tested on MATLAB >= 2020a.  You may get bugs if you use an older matlab version. Bombcell has been successfully used on Ubuntu (20.04 LTS "Focal Fossa"), Debian (11 "Bullseye" and 12 "Bookworm") and Windows 10.