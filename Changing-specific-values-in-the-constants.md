
## Changing constants to be used for segmenting ##
Some values in the constants may be modified for your data. For example, if your cells are quite smaller than E.coli and you are using E.coli constants, the SMALL_AREA_MERGE may cause cells to merge during linking. To change some specific values in the constants in the **settings directory** so that they can be used for future segmentations:

> % load the constants you would like to change

> CONST = loadConstants('60xec');

> % change the constant value, to the value you wish

> CONST.trackOpti.SMALL_AREA_MERGE = 20; 

> % **navigate to SuperSegger/settings**

> % and save the constant with the name you would like to call it, in this example 'myNewConst'

> save ('CONST', '-struct', 'myNewConst');

> % from now 'myNewConst' with your modified value, will appear in the GUI and can be used for segmenting images.

## Changing constants in the image directory for viewing ##
You can also change some values in the constants in your image folder, after you have segmented your data, to modify how things are viewed in SuperSeggerViewer. To do this, **first navigate to your image folder** and then:

> % load the constants you would like to change

> CONST = load('CONST.mat');

> % change the minimum score value for fluorescence channel 1 (c2 in the file naming convention) foci shown 

> CONST.getLocusTracks.FLUOR1_MIN_SCORE = 1;

> % change the order of colors of the fluorescence channels

> CONST.view.fluorColor = {'g','r','y','b','c','o'};

> % and save the constant on top of the old constant

> save ('CONST', '-struct', 'CONST');

> % If you open SuperSeggerViewerGui again, it should use the modified values.