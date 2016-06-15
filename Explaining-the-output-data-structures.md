

The most commonly used files for analysis are the single-cell information files and the clist file, an array with non-time-dependent information on each cell that can be used to gate the cell files in respect to one of those quantities.

# The cell data files

For each cell a separate .mat file is created with a separate id under the xy#/cell/ directory. Files starting with a **capital letter ‘C’** went through a full cell cycle (birth and death/division), where as a small ‘c’ indicates a non full cell cycle.

Each single-cell file has the following information:         
* CellA: a cell array with frame-by-frame information (details below)  
* death: frame at which the cell divided or disappeared
* birth:  frame at which the cell was born or appeared
* divide: 1 if successful division was observed
* sisterID: id of the sister cell
* motherID: id of the mother cell
* daughterID: ids of the two daughter cells
* ID: id of the cell
* neighbors: ids of the cells neighboring this cell
* stat0: 0: birth was not observed, 1: division was not observed, 2: Full cell cycle
* ehist: history of errors, sum of all errors
* contactHist: number of neighboring cells
* The first frame of the cell : data.CellA{1}
* data.CellA{1}.
* xx: coordinates of padded bounding box in x -axis
* yy: coordinates padded bounding box in y -axis
* mask: logical (1 and 0) image of the cell mask, unoriented
* r_offset : global coordinates of the top left edge of the cell’s bounding box, useful for plotting quantities at global coordinates on the mask, phase and fluor with the size of the bounding box.
* BB: start and end coordinates of padded cell bounding box
* edgeFlag: true if the cell is at the edge of the image
* phase: the cropped phase image of the cell
* coord: coordinates, area, and orientation, see below
* length: (1) length and (2) width of the box surrounding mask
* cellLength: (1) max length and (2) mean width of the cell
* pole : orientation of the cell pole, see below
* fluor1 : image for the first fluorescence channel (fluor2 if there is a 2nd channel)
* fuor1mm : min and max of fluorescence channel 1 (fluor2mm if there is a 2nd channel)
* fl1 : statistics of fluor1, see below (fl2 if there is a 2nd channel)
* cell_dist : distance to the edge of the colony
* gray : average phase gray value in cell region
* locus1 : Focus fitting for channel 1, see below (locus2 if there is a second channel)        
* r : global coordinates of cell centroid (midpoint of cell)
* error: segmentation error list
* ehist : ehist is the sum of all errors in the region’s history
* contactHist : 1 if cell is in contact with other cell
* stat0: 0  if cell birth was not observed, 1 if cell birth was observed but no good division at the end of the lifetime, 2 if good cell birth and division were observed.

The coord field contains a lot of cell specific info related to cell coordinates:
data.CellA{1}.coord =
       *  A: Area of cell mask
*         r_center: geometrical center of the cell (global coordinates)
*         box: coordinates of box surrounding cell (along e1 and e2 with length and width of the cell)
*         xaxis: coordinates of major principal axis (end and start point)
*         yaxis: coordinates of minor principal axis  (end and start point)
*         I: Moment of inertia of cell mask
*         e1: major principal axis unit vector
*         e2: minor principal axis unit vector
*         rcm: position of center of mass for the cell mask (global coordinates)
*  
The pole field contains info pertaining to the cell pole and pole ages:
data.CellA{1}.pole =
      *  e1: major principal axis unit vector
*        op_ori: 1 if old pole is in the direction of e1, -1 if the old pole is in the opposite direction.
*        op_age: age of old pole in cell cycles, NaN if no birth is observed
*        np_age: age of new pole in cell cycles
 
The locus field contains info from locus fitting
data.CellA{1}.locus1(1) =
    *   r: locus position (global coordinates)
*       score: score from focus fitting (Intensity / Intensity_std_b)
*       intensity: raw intensity
*       shortaxis: focus position along the cell’s short axis in local coordinates (0 is the cell center)
*       longaxis: focus position along the cell’s long axis in local coordinates (0 is the cell center)
The fluor field contains statistics about the fluorescence ;
* fl1.sum : sum of fluorescence
* fl1.r : the coordinates of the center of mass of the fluorescence
* fl1.Ixx : 2nd moment of fluorescence along X
* fl1.Iyy : 2nd moment of fluorescence along X
* fl1.Ixy : 2nd moment of fluorescence along XY


# The clist data file
This file stores single-value (non-time dependent) information about the cells, e.g. mean fluorescence, number of neighbors, birth time, etc. It can be used to gate cells on specific parameters without having to load every cell file, but can also be used for visualizing single value information for your dataset. An individual clist is stored in each xy directory.
The initial clist quantities stored can be obtained by typing clist.def’.


# The _seg.mat data files
A seg file is created for each time frame and in each xy position, during the first pass of segmentation. It contains the following information :
* mask_bg: image of background mask, where cell clumps are white (1) and background is black (0)
* mask_cell: image where the cells appear white and the background is black
* phase: original phase image
* crop_box: alignment information for the specific image
* segs: structure explained below
* phaseMagic: phase image with magicContrast applied to increase subcellular contrast
* segs_good: image with the segments determined as correct
* segs_bad: image with the segments determined as incorrect
* segs_3n: image with the segments determined as should never be switched off
* segs_label: image of bwlabel of good and bad segs.
* score: array of scores for each segment
* scoreRaw: array of raw score for each segment
* props: array of properties for each segment
*         info: array of segment parameters that are used to generate the raw score, look below
* the minimum phase intensity on the seg
* the mean phase intensity on the seg
* area of the segment
* the mean second d of the phase normal to the seg
* second d of the phase normal to the seg at the min pixel
* second d of the phase parallel to the seg at the min pixel
* min area of neighboring regions
* max area of neighboring regions
* min lengths of the minor axis of the neighboring regions
* max lengths of the minor axis of the neighboring regions
* min lengths of the major axis of the neighboring regions
* max lengths of the major axis of the neighboring regions
* length of minor axis
* length of major axis
* square of length of major axis
* max length of region projected onto the major axis segment
* min length of region projected onto the major axis segment
* max length of region projected onto the minor axis segment
* min length of region projected onto the minor axis segment
* The _err.mat  data files
* There is also an err file for each time frame and in each xy position. The err file is created after the linking and error resolution phase of segmentation. They contain the same information as the _seg.mat files above with one extra structure called regs :
* regs: [1x1 struct]
* regs_label:  an image with pixels of 0 where the background is, and pixels of the id of the region where the region is located.
* props: structure of properties generated by regionprops
* num_regs: number of regions found
* dA: area change for the linking in the map from r
* eccentricity: array of long axis of region / short axis of region
* L1: array of long axis length of each region
* L2: array of short axis length of each region
* contact: array, 1 if region is in contact with another region (<5 pixels)
* neighbors: cell array of IDs of neighbors of each region
* contactHist: array, 1 if cell has been in contact with other cells
* info: the fields used for scoring the regions. The fields can vary according to the scoring function used in CONST.regionScoreFun.fun. The names of the fields should be at CONST.regionScoreFun.names.
* For cellprops3 the fields are the following :
* long axis of the region
* mean of the short axis of the region
* neck width
* maximum of the short axis of the region
* variance of the short axis of the region
* <width sin pi s/S >
* <width sin pi 2s/S>
* <width sin pi 3s/S>
* RoundIndOver
* RoundIndUnder '
* Area
* max dtheta^2
* <theta sin pi s/2S >
* <theta sin pi s/S  >
* <theta sin pi 3s/2S>
* <theta sin pi 2s/S >
* 1/long axis
* 1/mean short axis
* Min End Width
* round end min
* round end max
* scoreRaw: region’s raw score
* death: array with frame of region death/division
* deathF: array with 1 if region died, divided in this frame
* birth: array with frame of cell birth
* birthF:  array, true if region was born in this frame
* age: array for region’s age in frames
* divide: array, 1 if division was observed
* ehist: array with sum of errors up to this frame in cell history
* stat0: array with cell status, 0 - error or birth not observed, 1 - cell was the result of a good birth, 2 - cell was result of good birth and divided successfully (set by trackOptiCellMarker)
* sisterID: array with Cell ID of sister cells/regions
* motherID: array with Cell ID of mother cell/region
* daughterID: cell array with Cell ID of daughter cells
* ID: ID of each cell
* map: map structure
* error: error structure with the following fields
* .f: error found from current -> forward frame
* .r: error found from current -> reverse frame
* .label: String containing a description of the error

       
# The CONST file ( Segmentation parameters)

* ResFlag: string that indicates which one of the resolutions was used
* align:
*         ALIGN_FLAG : 1 to align the images
* imAlign: these values are set for the alignment of the different channels and phase images for our microscope - you may wish to change them to your microscope's settings.
*         DAPI: [-0.0354 0 1.5500 -0.3900]  
*             mCherry: [-0.0512 0 -1.1500 1]
*                 GFP: [0 0 0 0]
*                 out: {CONST.imAlign.GFP, ...    : set this to the channel 1 you used for the data set
* CONST.imAlign.GFP,...  : channel 2
* CONST.imAlign.GFP};  : channel 3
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
*         OPTI_FLAG : 1 to optimize segments based on regions’ shape
*          segmentScoreFun: function used for scoring the segments
*              segFun: function used for identifying segments and regions.
* superSeggerOpti: parameters for segment identification and optimization
* for the initial creation of background and cell clump mask
* MIN_BG_AREA: cell colonies with area less than this are removed from the background mask.
*                     THRESH1: threshold used for background mask to separate cell clumps and background
*                     THRESH2: threshold used for background mask to separate regions between cell
*              Amax: maximum area of colonies to be filled in when the background mask is made.
*         crop_rad: radius used for eroding the background mask
*         Used by the contrast enhancing filter
*                MAGIC_RADIUS: radius for the contrast enhancing filter (proportional to the width of the cell)
*                     CUT_INT: minimum intensity to remove the bright halos from the background mask
* MAGIC_THRESHOLD: intensities below this are set to 0, so that intensity differences within a cell region are minimized (to find less bad segments).
*               
* for identifying good and bad segments
*         SMOOTH_WIDTH: Width in pixels of the gaussian used to smooth the raw phase image
*                   MAX_WIDTH: Width threshold for the iterative segment refinement. More segments are added to the regions whose short axis is greater than this number.          
*              A: neural network with coefficients to generate a segment’s score
*                    NUM_INFO: number of segment properties used for score generation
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
*          NUM_INFO: amount of variables in E region scoring matrix
*                  fun: function used to calculate region score
*                props: function used to calculate region properties
*                    E: coefficients for scoring a region
*                names: names of the region properties used to calculate region score
* trackOpti: for cell linking between the frames
* MIN_AREA: regions with area smaller than these are deleted (bubbles, dust etc)
* pole_flag: 1 to find new and old poles in snapshot analysis
*              DA_MAX: maximum change in area allowed for linking
*              DA_MIN: minimum change in area allowed for linking
*                     REMOVE_STRAY: remove regions that do not map to anything in the previous and next frame
* OVERLAP_LIMIT_MIN: minimum amount of overlap to link two regions.
*                    NEIGHBOR_FLAG: finds cell neighbors
*             SCORE_LIMIT_DAUGHTER: score for daughter cell to be marked as a good cell division
*               SCORE_LIMIT_MOTHER:  score for mother cell to be marked as a good cell division
*              MIN_CELL_AGE: minimum cell age for good complete cell cycles
* linkFun : function used for linking regions
* LYSE_FLAG : 0 - not used in release version
* trackLoci:
* numSpots: Array for the max number of loci to fit in channel. Empty leads to no spots fit.
* fluorFlag: 1 to compute statistic for fluorescence image for each cell. Includes summed fluor intensity, center of intensity and second moments of intensity distribution.
* gate: you can load a gating file here, that create cell files only within the gate
* getLocusTracks: used to display fluorescence analysis
* .FLUOR1_MIN_SCORE: foci with score below this will not be shown in superSeggerViewer
*             .FLUOR2_MIN_SCORE: foci with score below this will not be shown in superSeggerViewer
*                   .FLUOR1_REL: not used in segmentation
*                   .FLUOR2_REL: not used in segmentation
*                     .TimeStep: time between frames, used for analysis
*                    .PixelSize: size of pixels in um, used for analysis
* view: used for superSeggerViewer
* .showFullCellCycleOnly : show only cells for which birth and death were observed
* .orientFlag: orient the cells along the x axis
* .falseColorFlag: show with false color
* .maxNumCell: maximum number of cells to be used for the calculation of consensus images etc
*          .LogView: show log of fluorescence to reduce variation at high intensity
* super resolution constants - not supported in the released version
* findFocusSR
* SR

The scoring of the segments is based on a neural network trained on 19 parameters found in the err/seg files under segs.info. The scoring of the regions is based is based on a neural network trained on 21 parameters found in the err/seg files under regs.info.