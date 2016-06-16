
# Customizing and Accessing the Clist

To change the set of variables that will be stored in the Clist, users can edit the trackOptiClist function in the SuperSegger software package. The user can simply delete entries from the variable list, or add elements to the end of this list in a single line of code. This will update both the data and def fields of the Clist accordingly.
                                                
The Clist for each position from an imaging dataset is stored in that xy directory of the SuperSegger data output. To access the clist, simply use the command `clist = load(’clist.mat’)`. The Clist data structure will now be stored in the variable ”clist,” containing the data and def fields.
Creating a Histogram                        

To generate a histogram for a single variable in the Clist, the gateHist function is used. The gateHist function accepts the Clist data structure and the column number of the desired variable as inputs, and outputs a histogram of all cell values of this variable.
                                                
Example: To view a histogram of the birth lengths of all cells, use the command `gateHist(clist, 10)`.
                                                
To view the population density of a characteristic rather than a histogram of values, use the function gateHist- Den. Example: To view a plot of the cell population density of cell length values at cell birth, use the command `gateHistDen(clist,10)`.
                                                
To create bivariate histograms, the gateHistDot function is used. This function accepts the Clist, and a 2x1 array of column numbers for the desired cell characteristics.
                                                
Example: To investigate the relationship between cell birth length and cell birth width (in columns 10 and 12 of the data matrix), use `gateHistDot(clist, [10,12])` to view a bivariate histogram of cell birth length and width.


# Using the Time-Clist
The 3D clist can be found at `clist.data3D`, which is a 3D matrix of [Cells x 3DClist Dimensions x Time frames]. The names of the fields can be found  under ``clist.def3d'``. To plot something from the time clist you can use : `plotClist3D(clist,ind)` where ind is the index of the definition you are interested in.


# Setting Gates on the Clist                        

To set gates for a single variable independently, the gateMake function is used. The gateMake function accepts the initial Clist and the column number of the desired cell characteristic as inputs. It then generates a histogram of the characteristic values. This histogram is interactive; the user may click on the lower and upper limits of desired values in the histogram. It then outputs the Clist with an added field, entitled ”gate,” carrying information about which characteristic has been gated, and what they cutoff values are.
                                                
Example: To analyze the cell length of only the red cells, the user starts by sorting out only the red cells using the command `clist = gateMake(clist, 23)` to generate an interactive histogram of red fluorescence. They use their cursor to select the region of the histogram representing cells with high red fluorescence intensity. The resulting output Clist now carries a gate field, indicating the lower and upper red fluorescence intensity cutoffs. Now, when they use `gateHist(clist,10)` to plot a histogram of cell lengths, the software applies these cutoff values and plots only the lengths of those cells with high red fluorescence. The cells have been automatically and quickly sorted according to the user’s specifications.
                                        
To select or gate to cells meeting two sets of criteria simultaneously, the gateMakeDot function is used. The gateMakeDot accepts the clist, and two desired cell characteristics as inputs, then generates a bivariate histogram of these two sets of values. As with the gateMake function, this histogram is interactive; the user may draw an outline around the cells they wish to include in their Clist to gate, or sort, the desired cells. The function then outputs the Clist with a new gate variable containing these user-identified specifications. These gates are applied whenever the user employs the gateHist, gateHistDen and gateHistDot functions. If the user ever wishes to remove these gates, they may simply set the gate field to be empty to remove the gates.
                                        
Example: To select cells meeting both red and green fluorescence criteria simultaneously (i.e. cells with high red and low green fluorescence), use the command `gateMakeDot(clist, [21, 23] )),` where 21 and 23 are the column numbers for red and green fluorescence.
                                        
# Restoring the ungated Clist                

One of the great benefits of sorting cells by using the gating field, is that no cell data is ever lost. The data field of the Clist remains unchanged when gates are set. The sorting occurs by allowing only the cells meeting the gating criteria to be shown. To return to viewing the complete (ungated) Clist, the user can simply remove the gates, by using the command `clist.gate = [ ]`.                                         