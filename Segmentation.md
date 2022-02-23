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