### Installing bombcell 

To begin using Bombcell, clone the [repository](https://github.com/Julie-Fabre/bombcell/bombcell) and the [dependencies](#Dependencies).

If you want to compute ephys properties, change your working directory to `bombcell\ephysProperties\helpers` in matlab and run `mex -O CCGHeart.c` to able to compute fast ACGs.

### Dependencies

- https://github.com/kwikteam/npy-matlab (to load .npy data in)

- If you have z-lib compressed ephys data, compressed with [mtscomp](https://github.com/int-brain-lab/mtscomp), you will additionally need the [zmat toolbox](https://uk.mathworks.com/matlabcentral/fileexchange/71434-zmat).

### Requirements 

Bombcell has been tested on MATLAB >= 2020a. You may get bugs if you use an older matlab version.