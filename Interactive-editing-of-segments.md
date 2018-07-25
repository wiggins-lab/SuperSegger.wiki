You can interactively modify the classification of segments (from true to false and vice versa) that they were incorrectly classified by the software as well as adding and subtracting pixels from the cell masks.

In SuperSeggerViewer click on ‘edit segments’. A window similar to the one shown below should appear. You can click on segments to change their state. Red are segments that are set to true and blue are segments set to false. Gray segments are fixed, usually surrounding the cells.


<p align = center>
<img src = "http://mtshasta.phys.washington.edu/website/images/image13mod.png" width = 400>
</p>

There are four different tools for modifying the segmentation:
(i)   To toggle segments on and off, use the "edge tool".
(ii)  To remove cells completely, use the "remove cell" tool.
(iii) Change a pixel to the background (remove the pixel from the cell mask), use the "background" tool.
(iv)  To add pixels to the cell mask, use the "cell mask" tool.

You must press the save button for each frame edited to retain changes.

You can revert the segmentation to the last saved version by pressing the revert button.

If you want your modifications to be reflected on the cell files you will have to **re-run the parts of SuperSegger that run after segmentation (linking, making the clist and cell files etc)**. To do that, click re-link on the same window panel.
