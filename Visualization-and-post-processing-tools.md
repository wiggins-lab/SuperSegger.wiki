
# Visualization of data and interactive post processing

## Initialize
superSeggerViewerGui can be used to visualize the data after they have been segmented, and create plots, histograms and other analysis figures. In order to load the gui version, type superSeggerViewerGui in the console window. 
Start then by selecting an image directory by pressing the folder icon at the top left (<img src = "http://mtshasta.phys.washington.edu/website/images/image11.png" width = 20>). This will open something similar to this:

<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/image21.png">
</p>

You can then zoom in (<img src = "http://mtshasta.phys.washington.edu/website/images/image16.png" width = 20>), zoom out (<img src = "http://mtshasta.phys.washington.edu/website/images/image14.png" width = 20>), pan (<img src = "http://mtshasta.phys.washington.edu/website/images/image01.png" width = 20>), and save (<img src = "http://mtshasta.phys.washington.edu/website/images/image24.png" width = 20>) the image by using the respective icons at the top left.

The GUI is divided into five panels: Main menu, display options, link options, output options, and clist/gate options. In the following, I will go through all the functionalities within each of these panels.

### Main menu

Here you can go to the previous or the next frame. This is also possible by using the left and the right arrow key (make sure your mouse is an arrow), respectively. You can also type in a specific frame number that you want to display.
The image directory shows the current folder presented which was set initially, and can be changed by using the folder icon (<img src = "http://mtshasta.phys.washington.edu/website/images/image11.png" width = 20>) at the top left. The channel is 0 for phase images and 1, 2, 3, etc. for fluorescence images. Finally, the xy directory corresponds to the xy directory presented.

### Display options
<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/supersegviews.png">
</p>


* Find cell #: Marks with an yellow X on the screen where the cell with the id number # is located.
* IDs: Displays the ID numbers of the cells on the image (shown above in panel A).
* Regions: Displays the ID numbers of the regions instead of the cells on the image.
* Cell fill: Displays filled cell regions. The different colors indicate the different states/errors of the cells (shown above in panel A).
  * Blue: Cells where both birth and division are observed (stat0 = 2).
  * Turquoise: Cells born from a good division but did not end to a good division (stat0 = 1).
  * Green: Cells of which a birth was not observed (strays or first frame cells).
  * Purple: Cells that had errors during linking.
  * Red outline: Cels which will divide on the next frame or have just divided.
* Cell outline: Shows the outlines of all the cells.
* Phase : Diplays the phase image when checked, and the mask when not checked. 
* Phase edit box : 0 - 1 weight of phase/mask image. 

* Cell poles: Old poles are marked with a ‘o’, new poles with a ‘*’, and the sisters are linked with a line from their centroids.
* Complete cell cycles: Uses only cells where a complete cell cycle was observed (both birth and division) in the post-processing calculations. It also creates a gate that gates for full cell cycle (stat0 = 2).

* Legend : displays a legend for the poles and cell fill.
* Region scores: Shows region scores. Scores are from 50 to -50, with 50 indicating a good region/cell.
* Use seg files: Uses the initial segmentation frame files, which are made before linking instead of the final frame files (error files). It shows region numbers instead of cells.

* False color: Displays fluorescence in false color (shown above in panel F).
* Filtered fluor: Filters the background fluorescence in the image shown (shown above in panel C).
* Foci scores: Shows the score of the foci fit to fluorescence (shown above in panel B and C).
* Log view: Shows log of fluorescence to reduce variation at high intensity.
* Composite : displays a composite image with all fluorescence channels found. Uses the color order set in the constants (CONST.view.fluorcolor).

##Link options
* Show linking: Displays lines from centroid to centroid from this frame to the previous and next frame.
* Show daughters: Shows the daughters in the linking.
* Show mothers: shows the mother in the linking.

## Edit segments: 
Opens another gui that will allow you to turn on and off segments (shown below). In red are the true segments and in blue the false segments. The fixed segments are gray.

<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/image13.png" width = 500>>
</p>

## Output options
**Double click** on the options to view the result. Some of the options may not appear if you did not run segmentation all the way through.

<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/output_fig_horiz.png">
</p>


* Save output as .mat: When ticked, the output options mentioned below will save a .mat file.
* Max cells: Maximum number of cells used for the output options.
* Cell # : Number used to display the cell kymograph, move, tower and lineage.
* Cell Kymo Calculates and shows a kymograph for the cell with the number # (shown in panel C above).
* Cell Movie: Creates a movie for fluorescence channel for the cell with id # for the duration of its lifetime. It gives you the option to save the movie at the end.
* Cell tower: Shows a rotated cell tower for the cell with the number # (shown in panel B above).
* Kymograph mosaic: Calculates and shows a mosaic of separate kymographs for all cells in the current xy position. (Limit of min( Max cells or 100 cells))
* Cell tower mosaic: Calculates and shows a mosaic of separate towers for all cells in the current xy position. (Limit of min( Max cells or 100 cells))
* Consensus kymograph: Calculates and shows the consensus kymograph for the current xy position. (Limit of min (Max cells or 1000 cells)). It creates an imArray that is used for future displays of consensus, so that it is not calculated again.
* Consensus: Calculates and shows the consensus image for the current xy position. (Limit of min (1000 cells, CONST.view.maxNumCell)) (Shown in panel A above). It creates an imArray that is used for future displays of consensus, so that it is not calculated again.
* Make field movie: Creates a movie for all time frames for the specific xy position using the visualization settings you have for superSeggerViewer. It will give you the option to choose the start, skip and end frame of the movie. It gives you the option to save the movie at the end.
* Make field mosaic: Creates a mosaic for all time frames for the specific xy position using the visualization settings you have for superSeggerViewer. It will give you the option to choose the start, skip and end frame of the movie.  (Shown in panel E above).
* Lineage : It displays a lineage tree for cells with more than 3 cells in their tree. It displays the trees for the cells in cell# or for all the cells if cell # is empty. It also displays the number of cells with the time frame and when the first error appears. (Shown in panel I above).

## Clist/Gate options
* Histogram: Displays a histogram for a quantity in the clist. (Shown in panel F above).
* Gate: Creates a gate on a quantity of your choice.
* TimeClist: Displays how the cells change in time (frame). (Shown in panel H above).
* Move gated cells: Moves cell files that are not within the gated limits to a separate folder.
* Plot two clists: Opens a dialog box where you can select two quantities in the clist. This will then display a bivariate histogram (dot plot) of these two quantities. (Shown in panel G above).
* Clist for all xy: It creates a combined clist for all xy positions and saves it in the main directory as clist_comp.mat.
* Clear gates: Deletes all gates made. If there is a number to the edit box next to it, it clears that specific gate.
* Exclude ids (from img): Excludes / Gates a space separated list of cell ID numbers in the outputs and image outlines. You can either type in the cell ID numbers that you want to exclude or you can select them by activating the ‘from img’ and then pressing on the image.
* Include ids (from img): Only the cells with ID numbers in the given space separated list are included in the outputs and outlined in the image. You can either type in the cell ID numbers that you want to include or you can select them by activating the ‘from img’ and then pressing on the image.

# For additional clist and gating options, the gateToolGui offers more extensive options. These options are broken into the following sections of the GUI:

## Clist loading
* Load clists : load clist(s) from directory entered in text box
* Add clist : add a clist from another folder
* Delete clist : remove the current clist from the loaded GUI clist list

## Save
* Save csv : saves you current clist as a csv so it may be used in analysis software external to matlab
* Save clist : saves your currently loaded clist to a .mat file

## Panel
* First drop down menu: select clist to act on. The all option allows you to act on all clists
* Time : This checkbox allows you to use the time-dependent 3D clist rather than the regular clist
* Next two drop down menus : Select up to two cell descriptors from the clist to act on using the clist actions in the next section...

## Clist actions
* Delete gate : removes all gates from the selected clist(s)
* Strip gated cells : remove cells from the clist which do not fall within gates
* Squeeze : treats several loaded clists as a single data set by making them a vertical set of clists (without actually combining the clists)
* Expand : when clists have been squeezed, the expand option allows you to treat them as separate entries again by making them a horizontal set of clists
* Close all figures : closes all open figures
* Name a clist : add a label to the selected clists. Now when data from these clists are plotted, the legend will list them by this name.

## Show
There are three different plot types which you can make. They are:
* Histogram : this creates a 1D or 2D histogram, depending on how many cell descriptors have been selected in the "Panel" section
* Kernel density estimator : this creates a 1D or 2D smoothed histogram, using a gaussian kernel on the histogram values
* Dot plot (2D only): this creates a 2D plot with one cell descriptor on the y- and one cell descriptor on the x- axis. Dots represent data points.
* Conditional (2D only) : this modifies the plot to show the conditional probability rather than the histogram values
* Density (2D only) : this modifies the plot to show  of the probability density rather than the histogram
* Errors (1D only) : shows the error on the mean of a 1D histogram
* States (1D only) : shows the mean, std, error for a 1D histogram
* Log : by checking the boxes following the Log box, you may choose to use a log scaling on the x, y, or z axes
* Show : displays the type of plot specified by above controls
* Make gate : allows you to use the generated interactive plot to select a gate

# If you wish to work with the gate tool directly rather than using the GUI, you can use the gateTool function in matlab. The extensive tutorial teaches you how to use this flexible data analysis tool!

<a><http://mtshasta.phys.washington.edu/website/gatetoolTutorial/tutorial.html></a>

