
## Changing constants to be used for segmenting ##
Some values in the constants may be modified for your data. For example, if your cells are quite smaller than E.coli and you are using E.coli constants, the SMALL_AREA_MERGE may cause cells to merge during linking. To change some specific values in the constants in the settings directory so that they can be used in the future for segmentation:

> % load the constants you would like to change

> CONST = loadConstants('60xec');

> % change the constant value, to the value you wish

> CONST.trackOpti.SMALL_AREA_MERGE = 20; 

> % navigate at SuperSegger/settings at this point

> % and save the constant with a new name, in this example 'myNewConst'

> save ('CONST', '-struct', 'myNewConst');

> % from now on you can use 'myNewConst' directly with your modified value.

## Changing constants in the image directory for visualizing ##
You can also change some values in the constants in your image folder to modify how things are viewed in SuperSeggerViewer. To do this, navigate to your image folder :

> % load the constants you would like to change

> CONST = load('CONST.mat');

> % change the minimum score value for fluorescence 1 (c2) foci shown 

> CONST.getLocusTracks.FLUOR1_MIN_SCORE = 1;

> % change the order of colors of the fluorescence channels

> CONST.view.fluorColor = {'g','r','y','b','c','o'};

> % and save the constant on top of the old constant

> save ('CONST', '-struct', 'CONST');

> % If you open SuperSeggerViewer again, it should use the modified values.