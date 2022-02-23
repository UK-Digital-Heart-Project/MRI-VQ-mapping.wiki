4. Mapping: ROI placement: Perfusion-GUIDE-Project-Hybrid (2015a)
--> Load desired study by clicking 'Open Cine-Stack'
--> Set ROI in MPA and create ideal curve. Keep AIF mean normalisation; don't switch to AIF peak
--> 
--> When satisfied, click 'CREATE MAPS'
--> Agree to 5.0 mapping threshold
--> Decline interpolation
--> OUTPUTS: (located within the results>perfusion>Hybrid-Mapping folder)
   --> HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001 folder 
	-->MTT, PBF, PBV, TTP, unfiltered-MTT, and unfiltered-PBV folders. These are... These will be read in by histograms?
	-->HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001.mat. This is the matlab-based quantitative map that will be read in by future investigations
	-->HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001.xlsx. This is an excel doc numerically describing the parameters chosen
	-->HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001-MPA-ROI.png. This is an image of the spatial location of the MPA on/at the chosen slice/epoch. 

-----
1. Open GUI via the shortcut on the desktop (pft_DceMriPerfusionGui.exe – Shortcut) 
2. Click Open Cine-Stack. Scroll to the .mat file of the desired patient. 
3. Choosing Last Usable Frame:
a. Go to ~Slice 96 to visualize the whole lung. 
b. Start at Epoch 1 and move over one epoch at a time until it is clear the lungs fail. 
That epoch is considered the “Last Frame.” Scroll one epoch back for the “Last 
Usable Frame.” 
c. Set what that Epoch is in the step above as the Last Usable frame below the graphs. 
[Image 1 - Epochs. Figure legend: Figure 1. While sliding through four epochs, note how the breathing fails at Epoch 13 (right-most image). 
Epoch 12 would therefore be selected as the Last Usable Frame. 
4. Choosing the MPA ROI:
a. Go to ~Epoch 2 and ~Slice 7. This should show the full heart and there should be 
visible contrast.
b. Navigate through the slices (to the right) until a circle of contrast appears that has 
split off to the right of the heart (in reality this is to the left, but speaking strictly in 
terms of the visualized scan). Scroll back and forth one or two epochs as well to 
check your accuracy; the whiter the circle the better. 
c. When the circle seems as perfectly circular as possible (this is typically between 
slices 25 and 45 and epochs 4 and 6), click Create MPA ROI. 
[Image 2 - Selecting MPA ROI. The MPA will not always be circular: differences in MPA shape at optimal ROI slice. Note that the 
MPA is typically capable of being visualized as a circle (left and centre), however, this is not always possible 
(right). The ROI should be placed at the slice in which the MPA is most circular while also not slanting to either 
the left or right.]
d. Place the blue circle produced inside the white circle. Change the blue circle’s size by 
dragging the arrows if necessary. 
e. Double click inside the blue circle to select and save the MPA ROI. 
5. Choosing the pixel for the Signal-Time Course
a. If you move your cursor around the white circle and the Signal-Time Course graph 
does not move, click Unfreeze Display.
b. Move the cursor around the white circle until the graphs of the AIF Peak and 
Truncated AIF Peak are as identical as possible to the Signal Time-Course and 
Truncated/Filtered Signal Time-Course. The AIF Peak curve should correspond to the 
Signal Time-Course curve and the Truncated AIF Peak curve should correspond to 
the Truncated/Filtered Signal Time-Course curve, respectively. 
c. Click again when this is the case. You can unfreeze and try repeatedly if necessary. 
6. Choosing the Deconvolution Method:
a. The trick for choosing the ideal deconvolution is that every change you make should 
make the Reside Function look increasingly like one half of a Dirac Delta Function. 
[Image 3 - 1/2 Dirac Delta Function. Figure 3. The blue line here is a good example of what half of a Dirac Delta Function should look like. [Adapted 
from https://oer.physics.manchester.ac.uk/AM/Notes/jsmath/Notesse5.html.]

[Image 4 - Signal Time courses for Residue functions. In this instance, the deconvolution via Regularization (Left) produces a delta function closer to 'ideal' than that of Truncated Singular Value Decomposition (Right) for this specific Residue Function.] 
 Ways of achieving this are as follows:
i. Move the Retain SV slider between groups of the red dots. 
ii. Choose Regularize rather than Truncate for the SVD options.
iii. Alter the Filtering slider. Ideally, do not surpass 1.0. 
b. Sometimes, the best way to achieve this is to actually go back to step 5 and choose a 
slightly different pixel. 
7. Down-sampling
a. Down-sampling is an optional step after all these choices have been made. This 
merges pixels, either by 2, 4, or 8. This also reduces the time taken to create the 
maps (2x Down-sampling is currently processing the maps 5.6x faster, on average) 
and therefore any post-processing adjustments. Ideally, do not surpass the x4 Downsampling option. N.B. any .mat or .exe file ending in _001 is indicative of Downsampling to x1 (therefore is sometimes also referred to as Dsx1 or No Ds), while 
those ending in _002 are indicative of Down-sampling to x2 (also referred to as 
Dsx2). It is imperative that this naming methodology is conserved. 
8. Create the Maps 
a. Click CREATE MAPS when ready to produce a map.
9. When asked to set the threshold, type in 5.0. 
10. This protocol is identical for the Co-Registered mapping, but instead choose the .mat file 
with HH00XX_TWIST_MM_Spline_Coregistered_MAPPING_001 in the name.