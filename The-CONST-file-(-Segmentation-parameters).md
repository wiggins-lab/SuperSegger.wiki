
* ResFlag: string that indicates which one of the resolutions was used

* align:
  * ALIGN_FLAG : 1 to align the images
* imAlign: these values are set for the alignment of the different channels and phase images for our microscope - you may wish to change them to your microscope's settings.
  * eg. DAPI: [-0.0354 0 1.5500 -0.3900], mCherry: [-0.0512 0 -1.1500 1]

To obtain these values use : 

` im_base = imread('path/of/brightfield/in/non/shifted/channel.tif') `

 `im_shifted = imread('path/of/brightfield/in/shifted/channel.tif') `

`[out,~,~] = intAlignIm(im_shifted, im_base, 100 );`

The values in 'out' are the four values  needed for the shifted channel.
  * out: {CONST.imAlign.GFP, CONST.imAlign.GFP, ...} set this to the order of channels (c1,c2,..) for the specific dataset.
  * AlignToFirst: align to first image instead of previous image in the time series
  * AlignChannel: channel to be used for alignment
  * medFilt: use a median filter while aligning

* parallel:
  * parallel_pool_num: number of parallel workers
  * xy_parallel : not used anywhere in the code.
  * PARALLEL_FLAG : 1 to run superSegger on parallel
  * show_status: 1 to display segmentation status
  * verbose: 1 it displays more information about the stage, 0 only displays the current stage.

* seg: parameters for segment identification and optimization
  * OPTI_FLAG : 1 to optimize segments based on regions’ shape
  * segmentScoreFun: function used for scoring the segments
  * segFun: function used for identifying segments and regions.

* superSeggerOpti: parameters for segment identification and optimization for the initial creation of background and cell clump mask
  * MIN_BG_AREA: cell colonies with area less than this are removed from the background mask.
  * THRESH1: threshold used for background mask to separate cell clumps and background
  * THRESH2: threshold used for background mask to separate regions between cell
  * Amax: maximum area of colonies to be filled in when the background mask is made.
  * crop_rad: radius used for eroding the background mask
  *  MAGIC_RADIUS: radius for the contrast enhancing filter (proportional to the width of the cell)
  * CUT_INT: minimum intensity to remove the bright halos from the background mask
  * MAGIC_THRESHOLD: intensities below this are set to 0, so that intensity differences within a cell region are minimized (to find less bad segments).               
  * SMOOTH_WIDTH: Width in pixels of the gaussian used to smooth the raw phase image
  * MAX_WIDTH: Width threshold for the iterative segment refinement. More segments are added to the regions whose short axis is greater than this number.          
  * A: neural network with coefficients to generate a segment’s score
  * NUM_INFO: number of segment properties used for score generation
  * MAX_SEG_NUM: Above this number of segments, it uses only the segment score for optimization.

* regionOpti: parameters for region optimization
  * MAX_NUM_RESOLVE : max number of segments to be explored with simulated anneal
  * MAX_NUM_SYSTEMATIC: max number of segments to be explored systematically
  * CutOffScoreHi: segments with scoreRaw above this are not modified during region optimization
  * CutOffScoreLo: segments with scoreRaw below this are not modified during region optimization
  * Nt: used to set the maximum number of steps during simulated anneal
  * ADJUST_FLAG: 1 to adjust the max steps in simulated anneal with the number of segments
  * MAX_WIDTH: : regions with width larger than this are optimized in region optimization.
  * MAX_LENGTH: regions with length larger than this are optimized in region optimization.
  * DE_norm: relative weight of segment scores versus cell scores when optimizing the regions.

* regionScoreFun: for region scoring
  * NUM_INFO: amount of variables in E region scoring matrix
  * fun: function used to calculate region score
  * props: function used to calculate region properties
  * E: coefficients for scoring a region
  * names: names of the region properties used to calculate region score

* trackOpti: for cell linking between the frames
  * MIN_AREA: regions with area smaller than these are deleted (bubbles, dust etc)
  * DA_MAX: maximum change in area for error to be marked. 
  * DA_MIN: minimum change in area for error to be marked.
  * REMOVE_STRAY: remove regions that do not map to anything in the previous and next frame
  * OVERLAP_LIMIT_MIN: minimum amount of overlap to link two regions.
  * NEIGHBOR_FLAG: finds cell neighbors
  * MIN_CELL_AGE: minimum cell age for good complete cell cycles
  * linkFun : function used for linking regions
  * LYSE_FLAG : 0 - not used in release version
  * SMALL_AREA_MERGE: in the linking phase, regions area smaller than this may be merged with the ones next to them.
  * MIN_AREA_NO_NEIGH: regions with area below this and no neighbors are discarded (bubbles, dust etc) - keep this value very small ~ 20.
  * MIN_AREA: regions with area smaller than these are deleted (bubbles, dust etc) - keep this value very small ~5.

* trackLoci:
  * numSpots: Array for the max number of loci to fit in channel. Empty leads to no spots fit.
  * fluorFlag: 1 to compute statistic for fluorescence image for each cell. Includes summed fluor intensity, center of intensity and second moments of intensity distribution.
  * gate: you can load a gating file here, that create cell files only within the gate

* getLocusTracks: used to display fluorescence analysis
  * FLUOR1_MIN_SCORE: foci with score below this will not be shown in superSeggerViewer
  * FLUOR2_MIN_SCORE: foci with score below this will not be shown in superSeggerViewer
  * FLUOR1_REL: not used in segmentation
  * FLUOR2_REL: not used in segmentation
  * TimeStep: time between frames, used for analysis
  * PixelSize: size of pixels in um, used for analysis

* view: used for superSeggerViewer
  * showFullCellCycleOnly : show only cells for which birth and death were observed
  * orientFlag: orient the cells along the x axis
  * falseColorFlag: show with false color
  * maxNumCell: maximum number of cells to be used for the calculation of consensus images etc
  * LogView: show log of fluorescence to reduce variation at high intensity

* super resolution constants - not supported in the released version
  * findFocusSR
  * SR

The scoring of the segments is based on a neural network trained on 19 parameters found in the err/seg files under segs.info. The scoring of the regions is based is based on a neural network trained on 21 parameters found in the err/seg files under regs.info. For more information about this parameters looks at the [Frame files](https://github.com/wiggins-lab/SuperSegger/wiki/Frame-files).