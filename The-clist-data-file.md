The clist file has two matrices : clist.data and clist.data3D.
 
The **clist.data** matrix stores single-value (non-time dependent) information about the cells, e.g. mean fluorescence, number of neighbors at birth, birth time, long axis length at birth etc. It can be used to gate cells on specific parameters without having to load every cell file, but can also be used for visualizing single value information for your dataset. An individual clist is stored in each xy directory.

The initial clist quantities stored can be obtained by typing clist.def’.

Here is what is currently in the clist : 
> 
    '1 : Cell ID'
    '2 : Region Num birth'
    '3 : Region Num death'
    '4 : Cell birth Time'
    '5 : Cell Division Time'
    '6 : Cell Age'
    '7 : Old Pole Age'
    '8 : Error Frame'
    '9 : stat0'
    '10 : Long Axis'
    '11 : Long Axis death'
    '12 : Short Axis birth'
    '13 : Short Axis death'
    '14 : Area birth'
    '15 : Area death'
    '16 : Region Score birth'
    '17 : Region Score death'
    '18 : x position birth'
    '19 : y position birth'
    '20 : fluor1 sum'
    '21 : fluor1 mean'
    '22 : fluor2 sum'
    '23 : fluor2 mean'
    '24 : Number of neighbors'
    '25 : Region gray val'
    '26 : locus1_1 longaxis'
    '27 : locus1_1 shortaxis'
    '28 : locus1_1 score'
    '29 : locus1_1 Intensity'
    '30 : locus1_2 longaxis'
    '31 : locus1_2 shortaxis'
    '32 : locus1_2 score'
    '33 : locus1_2 Intensity'
    '34 : locus1_2 longaxis'
    '35 : locus1_3 shortaxis'
    '36 : locus1_3 score'
    '37 : locus1_3 Intensity'
    '38 : locus1_4 longaxis'
    '39 : locus1_4 shortaxis'
    '40 : locus1_4 score'
    '41 : locus1_4 Intensity'
    '42 : locus1_5 longaxis'
    '43 : locus1_5 shortaxis'
    '44 : locus1_5 score'
    '45 : locus1_5 Intensity'
    '46 : locus_1_1_longaxis pole_align'
    '47 : locus_1_1_longaxis normalized pole_align'
    '48 : locus1_1_longaxis normalized'
    '49 : locus1_2_longaxis normalized'
    '50 : locus1_3_longaxis normalized'
    '51 : locus1_4_longaxis normalized'
    '52 : locus1_5_longaxis normalized'
    '53 : locus1_1_shortaxis normalized'
    '54 : locus1_2_shortaxis normalized'
    '55 : locus1_3_shortaxis normalized'
    '56 : locus1_4_shortaxis normalized'
    '57 : locus1_5_shortaxis normalized'
    '58 : locus1_1_gaussianFitWidth'
    '59 : locus1_2_gaussianFitWidth'
    '60 : locus1_3_gaussianFitWidth'
    '61 : mother ID'
    '62 : daughter1 ID'
    '63 : daughter2 ID'
    '64 : dl max'
    '65 : dl min'
    '66 : l/l_birth'
    '67 : fluor1 sum death'
    '68 : fluor1 mean death'
    '69 : fluor2 sum death'
    '70 : fluor2 mean death'
    '71 : locus1_1 longaxis death'
    '72 : locus1_1 shortaxis death'
    '73 : locus1_1 score death'
    '74 : locus1_1 Intensity death'
    '75 : locus1_2 longaxis death'
    '76 : locus1_2 shortaxis death'
    '77 : locus1_2 score death'
    '78 : locus1_2 Intensity death'
    '79 : locus1_2 longaxis death'
    '80 : locus1_3 shortaxis death'
    '81 : locus1_3 score death'
    '82 : locus1_3 Intensity death'
    '83 : locus1_4 longaxis death'
    '84 : locus1_4 shortaxis death'
    '85 : locus1_4 score death'
    '86 : locus1_4 Intensity death'
    '87 : locus1_5 longaxis death'
    '88 : locus1_5 shortaxis death'
    '89 : locus1_5 score death'
    '90 : locus1_5 Intensity death'
    '91 : locus1_1_gaussianFitWidth death'
    '92 : locus1_2_gaussianFitWidth death'
    '93 : locus1_3_gaussianFitWidth death'
    '94 : long axis/short axis birth'
    '95 : long axis/short axis death'
    '96 : Neck Width'
    '97 : Maximum Width'
    '98 : Cell Dist to edge'

> For a more detailed description of each of these values, please see the Cell Descriptors List at the end of this page.

The **clist.data3D** or Time-Clist is a 3D matrix which contains [Cells x 3DClist Dimension x Time frames]. It contains a quantity for each cell and each time frame. Examples of quantities included are average fluorescence, long axis length, area. The names of the fields can be found under clist.def3d'.


CELL DESCRIPTORS LIST
'1 : Cell ID' -  This is a unique ID number assigned by SuperSegger to each identified cell in a dataset

'2 : Region Num birth' - Identification number assigned by SuperSegger to the region of this cell in "Cell Birth Time" frame

'3 : Region Num death' - Identification number assigned by SuperSegger to the region of this cell in "Cell Divsion Time" frame

'4 : Cell birth Time' - The frame number in which the cell is born. This will be frame 1 if the cell was already present in the first frame, and therefore will be 1 for all cells in a snapshot experiment.

'5 : Cell Division Time' - The frame number in which the cell is last identified, either due to division, death (lysis) or the end of the dataset. If the cell was present in the final frame, this will be the last frame. It will therefore be 1 for all cells in a snapshot experiment.

'6 : Cell Age' - The number of frames in which the cell "lived" or was identified. This if simply the difference between the cell division and birth times (plus one).

'7 : Old Pole Age' - Number of generations the old pole of a cell has existed

'8 : Error Frame' - The first frame in which SuperSegger has an error for this cell

'9 : stat0' - Indicator of cell birth and death. For 

'10 : Long Axis' - Length of the long axis of the cell in the "Cell Birth Time" frame

'11 : Long Axis death' - Length of the long axis of the cell in the "Cell Division Time" frame

'12 : Short Axis birth' - Length of the short axis of the cell in the "Cell Birth Time" frame

'13 : Short Axis death' - Length of the short axis of the cell in the "Cell Division Time" frame

'14 : Area birth' - Area of the cell in the "Cell Birth Time" frame

'15 : Area death' - Area of the cell in the "Cell Division Time" frame

'16 : Region Score birth' - Score assigned by SuperSegger for the region of this cell in "Cell Birth Time" frame

'17 : Region Score death' - Score assigned by SuperSegger for the region of this cell in "Cell Birth Time" frame

'18 : x position birth' - Pixel number along the x axis for the center of the cell in the "Cell Birth Time" frame

'19 : y position birth' - Pixel number along the y axis for the center of the cell in the "Cell Birth Time" frame

'20 : fluor1 sum' - Fluorescence intensity integrated over the cell area for the Channel 1 Fluorescence in "Cell 
Birth Time" frame

'21 : fluor1 mean' - Average (by area) fluorescence intensity for the cell for the Channel 1 Fluorescence in "Cell Birth Time" frame

'22 : fluor2 sum' - Fluorescence intensity integrated over the cell area for the Channel 2 Fluorescence in "Cell Birth Time" frame

'23 : fluor2 mean' - Average (by area) fluorescence intensity for the cell for the Channel 2 Fluorescence in "Cell Birth Time" frame

'24 : Number of neighbors' - Number of other cells with boundaries touching this cell's boundary

'25 : Region gray val' - Brightfield intensity value for the region of this cell

'26 : locus1_1 longaxis' - Long axis position of the brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'27 : locus1_1 shortaxis'- Short axis position of the brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'28 : locus1_1 score' - Score assigned by focus identifier for brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'29 : locus1_1 Intensity' - Intensity of the brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'30 : locus1_2 longaxis' - Long axis position of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'31 : locus1_2 shortaxis' - Short axis position of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'32 : locus1_2 score' - Score assigned by focus identifier for 2nd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'33 : locus1_2 Intensity' - Intensity of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'34 : locus1_3 longaxis' - Long axis position of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'35 : locus1_3 shortaxis' - Short axis position of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'36 : locus1_3 score'- Score assigned by focus identifier for 3rd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'37 : locus1_3 Intensity' - Intensity of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'38 : locus1_4 longaxis' - Long axis position of the 4th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'39 : locus1_4 shortaxis' - Short axis position of the 4th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'40 : locus1_4 score'- Score assigned by focus identifier for 4th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'41 : locus1_4 Intensity' - Intensity of the 4th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'42 : locus1_5 longaxis' - Long axis position of the 5th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'43 : locus1_5 shortaxis' - Short axis position of the 5th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'44 : locus1_5 score'- Score assigned by focus identifier for 5th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'45 : locus1_5 Intensity' - Intensity of the 5th brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'46 : locus_1_1_longaxis pole_align' - Long axis position of the brightest focus in Fluorescence Channel 1, with cell oriented by old pole/new pole

'47 : locus_1_1_longaxis normalized pole_align' - Long axis position normalized to cell length of the brightest focus in Fluorescence Channel 1, with cell oriented by old pole/new pole

'48 : locus1_1_longaxis normalized' - Long axis position normalized to cell length of the brightest focus in Fluorescence Channel 1

'49 : locus1_2_longaxis normalized' - Long axis position normalized to cell length of the 2nd brightest focus in Fluorescence Channel 1

'50 : locus1_3_longaxis normalized' - Long axis position normalized to cell length of the 3rd brightest focus in Fluorescence Channel 1

'51 : locus1_4_longaxis normalized' - Long axis position normalized to cell length of the 4th brightest focus in Fluorescence Channel 1

'52 : locus1_5_longaxis normalized' - Long axis position normalized to cell length of the 5th brightest focus in Fluorescence Channel 1

'53 : locus1_1_shortaxis normalized' - Short axis position normalized to cell length of the brightest focus in Fluorescence Channel 1

'54 : locus1_2_shortaxis normalized' - Short axis position normalized to cell length of the 2nd brightest focus in Fluorescence Channel 1

'55 : locus1_3_shortaxis normalized' - Short axis position normalized to cell length of the 3rd brightest focus in Fluorescence Channel 1

'56 : locus1_4_shortaxis normalized' - Short axis position normalized to cell length of the 4th brightest focus in Fluorescence Channel 1

'57 : locus1_5_shortaxis normalized' - Short axis position normalized to cell length of the 5th brightest focus in Fluorescence Channel 1

'58 : locus1_1_gaussianFitWidth' - Width of the Gaussian fit to the brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'59 : locus1_2_gaussianFitWidth' - Width of the Gaussian fit to the 2nd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'60 : locus1_3_gaussianFitWidth' - Width of the Gaussian fit to the 3rd brightest focus in Fluorescence Channel 1 in "Cell Birth Time" frame

'61 : mother ID' - "Cell ID" of this cell's mother cell (the cell which divided to give birth to this cell)

'62 : daughter1 ID' - "Cell ID" of one daughter cell (cell formed through this cell's division)

'63 : daughter2 ID' - "Cell ID" of second daughter cell (cell formed through this cell's division)

'64 : dl max' - Maximum change in long axis length in a single frame during this cell's lifetime

'65 : dl min' - Minimum change in long axis length in a single frame during this cell's lifetime

'66 : l/l_birth' - Ratio of long axis lengths in "Cell Division Time" frame and "Cell Birth Time" frame

'67 : fluor1 sum death' - Fluorescence intensity integrated over the cell area for the Channel 1 Fluorescence in "Cell Division Time" frame

'68 : fluor1 mean death' - Mean (by area) fluorescence intensity for the cell for the Channel 1 Fluorescence in "Cell Division Time" frame

'69 : fluor2 sum death' - Fluorescence intensity integrated over the cell area for the Channel 2 Fluorescence in "Cell Division Time" frame

'70 : fluor2 mean death' - Mean (by area) fluorescence intensity for the cell for the Channel 2 Fluorescence in "Cell Division Time" frame

'71 : locus1_1 longaxis death' - Long axis position of the brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'72 : locus1_1 shortaxis death' - Short axis position of the brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'73 : locus1_1 score death' - Score assigned by focus identifier for brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'74 : locus1_1 Intensity death' - Intensity of the brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'75 : locus1_2 longaxis death' - Long axis position of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'76 : locus1_2 shortaxis death' - Short axis position of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'77 : locus1_2 score death' - Score assigned by focus identifier for 2nd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'78 : locus1_2 Intensity death' - Intensity of the 2nd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'79 : locus1_2 longaxis death' - Long axis position of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'80 : locus1_3 shortaxis death' - Short axis position of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'81 : locus1_3 score death' - Score assigned by focus identifier for 3rd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'82 : locus1_3 Intensity death' - Intensity of the 3rd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'83 : locus1_4 longaxis death' - Long axis position of the 4th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'84 : locus1_4 shortaxis death' - Short axis position of the 4th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'85 : locus1_4 score death' - Score assigned by focus identifier for 4th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'86 : locus1_4 Intensity death' - Intensity of the 4th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'87 : locus1_5 longaxis death' - Long axis position of the 5th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'88 : locus1_5 shortaxis death' - Short axis position of the 5th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'89 : locus1_5 score death' - Score assigned by focus identifier for 5th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'90 : locus1_5 Intensity death' - Intensity of the 5th brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'91 : locus1_1_gaussianFitWidth death' - Width of the Gaussian fit to the brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'92 : locus1_2_gaussianFitWidth death' - Width of the Gaussian fit to the 2nd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'93 : locus1_3_gaussianFitWidth death' - Width of the Gaussian fit to the 3rd brightest focus in Fluorescence Channel 1 in "Cell Division Time" frame

'94 : long axis/short axis birth' - Ratio of long to short axis lengths in "Cell Birth Time" frame

'95 : long axis/short axis death' - Ratio of long to short axis lengths in "Cell Division Time" frame

'96 : Neck Width' - Shortest short axis width found along the length of the cell

'97 : Maximum Width' - Longest short axis width found along the length of the cell

'98 : Cell Dist to edge' - Distance from cell center to edge of frame

Note that all length measurements are given in pixels.


