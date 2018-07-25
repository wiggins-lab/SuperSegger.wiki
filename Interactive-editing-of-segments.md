You can interactively modify the classification of segments (from true to false and vice versa) that they were incorrectly classified by the software as well as adding and subtracting pixels from the cell masks.

In SuperSeggerViewer click on ‘edit segments’. A window similar to the one shown below should appear. You can click on segments to change their state. Red are segments that are set to true and blue are segments set to false. Gray segments are fixed, usually surrounding the cells.


<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/image13mod.png" width = 400>
</p>

You must press the save button for each frame edited to retain changes.

If you want your modifications to be reflected on the cell files you will have to **re-run the parts of SuperSegger that run after segmentation (linking, making the clist and cell files etc)**. To do that, click re-link on the same window panel.
