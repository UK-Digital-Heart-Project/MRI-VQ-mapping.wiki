# Welcome to the MRI-VQ-mapping wiki!

MRI-VQ-mapping can be used to produce quantitative parametric maps of lung perfusion. 

The workflow entails the following components:
1. Data pickling (MATLAB 2017b)
2. Last-usable frame choice (MATLAB 2015a)
3. Co-registration (MATLAB 2017b)
4. Mapping (MATLAB 2015a)
5. Segmentation (MATLAB 2020a)
6. Create Overlays (MATLAB 2017b)
7. Quantitation (MATLAB 2015a)
8. Histograms (MATLAB 2017b)  

![](https://github.com/UK-Digital-Heart-Project/MRI-VQ-mapping/blob/master/wiki_images/GUI.png)


# 1. Data pickling (MATLAB 2017b) 

1. Run pft_CreateDataPickles.exe
Images transferred from Tigris as a DICOM folder (e.g., HH0XX_OECTEPH_[AcquisitionDate]_AERA) are stored in the Perfusion DICOMs folder. These need to be collated into a .mat file (e.g., 'HH0XX_TWIST.mat'). 

2. Select the folder (case) you wish to ‘pickle’

3. Click ‘open’
Pickling will begin automatically and the .mat file will be written to the Results section in 
results>Perfusion>Mapping

# 2. Last-usable frame choice (MATLAB 2015a)

Load the map to see where you will be setting the Last Usable Frame (LUF) for the case. 

1. Run pft_DceMriPerfusionGui.m. 
--> LUF: Perfusion-GUIDE-Project-Hybrid (2015aSP1). 
--> Load the 'HH0XX_TWIST.mat' file   
--> Click Open Cine-Stack. Scroll to the .mat file of the desired patient. Choosing Last Usable Frame: Go to ~Slice 96 to visualize the whole lung. Start at Epoch 1 and move over one epoch at a time until it is clear the lungs fail. 
That epoch is considered the “Last Frame.” Scroll one epoch back for the “Last Usable Frame.” Set what that Epoch is in the step above as the Last Usable frame below the graphs.
--> Nothing is created in this step. This is merely determining an LUF for subsequent file production.  


# 3. Co-Registration ( MATLAB R2017b)
Run pft_MultiModalCoregisterOnePickleFileInteractively.m. 
--> INPUT: Choose the desired 'HH0XX_TWIST.mat' file
--> Designate the LUF selected from above. 
--> Let the program run (three 'pyramids'-worth of loading for each epoch). 
--> OUTPUT: 'HH0XX_TWIST-MM-Spline-Coregistered' within the Perfusion DICOM folder  


There are two Co-Registration GUIs, the Co-Registration GUI and the Co-Registration Review 
GUI 
Co-Registration Review GUI 
1. Use the .exe shortcut on the desktop (pft_PerfusionCoregistrationReview.exe – Shortcut) 
2. Select desired .mat file 
3. Click ‘Open’
4
Co-Registration (Operation) GUI
1. Use the .exe shortcut on desktop (pft_MultiModalCoregisterOnePickleFileInteractively.exe –
Shortcut)
2. Select desired .mat file 
3. Click ‘Open’
4. Last usable frame selection: simply type in what the last usable frame was that you selected 
for the non-co-registered perfusion map for this patient. This can either be found in the MPA 
ROI tab of the excel spreadsheet saved automatically for each patient after the map is 
created, or you can check the separate excel spreadsheet you made with processing and 
post-processing notes 

# 4. Mapping (MATLAB 2015a)
# 5. Segmentation (MATLAB 2020a)
# 6. Create Overlays (MATLAB 2017b)
# 7. Quantitation (MATLAB 2015a)
# 8. Histograms (MATLAB 2017b)  
