# 1. Data Pickling (MATLAB 2017b) 
Data 'Pickling' is a process of combining various images within a folder (e.g., a DICOM folder, like HH0XX_OECTEPH_[AcquisitionDate]_AERA in the Perfusion DICOMs folder)  into a collated .mat file (e.g., 'HH0XX_TWIST.mat'), representing a single study. This process compiles and compresses the files for subsequent processing stages.   

1. Run pft_CreateDataPickles.exe.  
2. Select the folder (case) you wish to ‘pickle’
3. Click ‘open.’ 'Pickling' will begin automatically and the .mat file will be written to the Results folder in results>Perfusion>Mapping

# 2. Last-Usable Frame Selection (MATLAB 2015a)

A Last-Usable Frame (LUF) - the final frame that a patient has successfully held his/her breath - must be selected for each case as a data preparation and optimization step. This step is to ensure that data acquired after the breath-hold has failed is excluded from analysis. The following describes how to determine the Last Usable Frame setting. 

1. Run pft_DceMriPerfusionGui.m within Perfusion-GUIDE-Project-Hybrid to visualize the case. 
2. Select the desired 'HH0XX_TWIST.mat' file by clicking 'Open Cine-Stack'. Scroll to the .mat file of the desired patient. 
3. Determining the Last Usable Frame: Go to ~Slice 96 to visualize the whole lung. Start at Epoch 1 and scroll through the epochs until the lung bases clearly and suddenly drop. That epoch is therefore the first epoch that should be excluded. Thus, the previous epoch is the “Last Usable Frame.” Note this epoch down for the co-registration step. (See Figure 1.)
4. N.B. Other than noting down the LUF, nothing is created in this step. This stage is merely determining an LUF for subsequent file production.  

![image](https://user-images.githubusercontent.com/61734826/157296763-6e7fac8c-81b3-4f7b-8fbb-0c242a84fe81.png)

Figure 1. While sliding through four consecutive epochs, note how the breathing fails on the epoch of the right-most image. The previous epoch (centre right) would therefore be selected as the LUF. 

# 3. Co-Registration (MATLAB R2017b)

There are two Co-Registration GUIs, the Co-Registration GUI and the Co-Registration Review 
GUI. The Co-Registration GUI is an operation that both excludes the frames following the LUF and co-registers the remaining frames to one another, thereby mitigating cardiac and respiratory motion artefacts. The Review GUI visualizes the operations performed by the Operational GUI.    

Co-registration (Operation) GUI
1. Run pft_MultiModalCoregisterOnePickleFileInteractively.m. 
2. Choose the desired 'HH0XX_TWIST.mat' file
3. Click 'Open'
4. Designate the LUF determined from Stage 2.  
5. Once the program has completed, a .mat file entitled 'HH0XX_TWIST-MM-Spline-Coregistered' will appear in the Perfusion DICOM folder  


Co-Registration Review GUI 
1. Run pft_PerfusionCoregistrationReview.exe  
2. Select the desired .mat file 
3. Click ‘Open’

![image](https://user-images.githubusercontent.com/61734826/157302629-c03c9e6a-3a9d-4505-87c8-554b14ad79c5.png)

Figure 2. Overlaid original slice at two different epochs displays inter-epoch motion (left), co-registered slice at two different epochs displays reduced inter-epoch motion (centre), and original versus co-registered slice at the same epoch demonstrate the difference (right). 

# 4. Mapping (MATLAB 2015a)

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

# 5. Segmentation (MATLAB 2020a)
5. Segmentation [Segmentation and Quantitation] (2020a)
--> First have to make an ROI folder for the ROIs to go into. Do this by (see veb_Explanation of GUIs - update it's now a right click to add waypoint)

-------------
There are two Segmentation GUIs, the Segmentation and Quantitation GUI and the Grey 
Scale Segmentation GUI 
!Segmentation and Quantitation GUI
1. Use the .exe shortcut on the desktop (pft_DceMriPerfusionSegmentationQuantitation.exe –
Shortcut)
2. Click ‘Import Maps’
3. Import desired .mat file 
4. Click ‘Segment’ to create a folder of ROIs for the patient

!Grey Scale Segmentation GUI 
1. Use the .exe shortcut on the desktop (pft_DceMriPerfusionSegmentGrayscale.exe –
Shortcut)
2. Click ‘Import/Review’
3. Click ‘Open Cine-Stack’
4. Import desired .mat file. N.B. This is a selection of the original DICOMs, NOT a perfusion 
map.
5. Click ‘Select ROI Folder’
6. Choose the folder just created above in Step 4 of the ‘Segmentation and Quantitation 
GUI’ explanation 
7. Click ‘Segment’ to go into segmentation mode
8. Click ‘Create Right Lung ROI’ then Begin to segment by clicking around desired lung.
9. After the penultimate vertex has been made, to complete the ROI: either hover the mouse 
by the original vertex or double click near the original vertex.
If desired, to add a new vertex: Ctrl + ‘a’, hover, left click to add a new vertex (mouse arrow 
should become a triangle) 
If desired, remove a vertex: right click the vertex then select ‘delete’
10. When complete, double click inside the segmentation that you have created to temporarily 
save this selection as an ROI 
11. If you wish to amend or recreate the ROI, click ‘Delete Right Lung ROI.’ If you wish to amend
the ROI you just created, make sure the ‘Propagate ROI from previous slice’ box is checked. 
If you wish to completely recreate it, click to un-check this box before deleting the ROI. 
12. Repeat the above steps using the Left Lung ROI buttons (‘Create Left Lung ROI’ and ‘Delete 
Left Lung ROI’)
13. When complete, navigate to the next slice and repeat. 
14. When all the slices being included have both left and right lung ROIs (check that this is 
indeed the case by scrolling through one last time before continuing), go back into the 
Segmentation and Quantitation GUI and click ‘Quantify.’
The output parameter values are stored into an excel spreadsheet in the following location: 
Results>Perfusion>Segmentation>Quantitation>.xlsx file 

# 6. Create Overlays (MATLAB 2017b)
Create Overlays (2017b) -->OUTPUT: (located within the results>perfusion>Segmentation>Movies) 'HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001_Overlay_001'. You need to manually add an either _PBV, _PBF, MTT, or _TTP to the title for each respective video created

# 7. Quantitation (MATLAB 2015a)
Quantitation (2015a) --> Load up, Hit 'Quantify' -->OUTPUT: (results\Perfusion\Segmentation\Quantitation) 'HH0XX_TWIST-MM-Spline-Coregistered_HYBRID_001_QUANTIFICATION_001'

# 8. Histograms (MATLAB 2017b)  
Histograms (2017b) --> --> Histogram Montage ()