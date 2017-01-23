Some values in the constants may be modified for your data. For example, if your cells are quite smaller than E.coli and you are using E.coli constants, the SMALL_AREA_MERGE may cause cells to merge during linking. To change some specific values in the constants :

> % load the constants you would like to change

> CONST = loadConstants('60xec');

> % change the constant value, to the value you wish

> CONST.trackOpti.SMALL_AREA_MERGE = 20; 

> % navigate at SuperSegger/settings at this point

> % and save the constant with a new name, in this example 'myNewConst'

> save ('CONST', '-struct', 'myNewConst');

> % from now on you can use 'myNewConst' directly with your modified value.