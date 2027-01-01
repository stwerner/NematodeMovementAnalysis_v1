# NematodeMovementAnalysis_v1
A pipeline to extract and analyze body postures from recordings of crawling C. elegans worms.

  ## Introduction
  This is a compilation of MATLAB scripts to identify individual C. elegans worms in recordings and analyze the posture dynamics.
  This script has been used in the publication "Ophiocordyceps use a scramblase-binding peptide to manipulate zombie ants" by WC Beckerson et al.
  The pipeline includes the following steps:
  1) crop input file to region of interest specified by user
  2) identify the static background
  3) identify all moving objects
  4) associate objects across frames by spatial proximity
  5) extract time intervals, in which an object is tracked continuously, and link to worm identity
  6) extract midline (skeleton) of the worm
  7) merge all data into one mat-file, which in particular contains the skeleton points from tail to head and the ratio of worm area divided by circumference length for all worms and all time points
  8) extract a conversion factor between mm and pixels from the size of the petri dish


  ## Tutorial
  The tutorial illustrates the use of the whole pipeline. We provide example data of WT C. elegans worms (to be precise: young adult worms of the CGC1 strain, previously fed with RosettaTM 2 bacteria transformed with the empty pET-22b vector): "Worm Analysis Training Data.zip" (doi.org/10.5281/zenodo.25840913). The example data constitutes a 1min recording of multiple worms on an NGM plate as tiff files of 5120x5120 pixels with a frame rate of 30fps.

  First, the user specifies the region of worm movement in every recording and the images are cut and saved as h5-files.
  The inputfolder is a folder with subfolders of tiff-files, where each subfolder corresponds to a recording.
  The h5-files get the same name as the subfolders plus the region of interest and are saved in the outputfolder.
  The first tiff image for each recording is copied to the outputfolder as a reference, too.
  Further input parameters are an intensity threshold to identify objects and a rate at which the movement is inspected.
  ```
  Crop2PathTiff2H5(inputfolder, outputfolder, imagethreshold, inspectionrate);
  ```
  Next, the background is extracted by taking the 93% quantile intesity for every pixel as the worm is darker then the background (similar to the median but takeing into account that the worm might sit still for 93% of the recording).
  The sampinterval specifies a sub-sampling, such that not the whole data set needs to be loaded (especially if the worm does not move much between frames).
  ```
  [imagebg,diffimage,inputfile]=ExtractBackground(outputpath,dataid, sampinterval);
  ```
  Afterwards, all moving objects are extracted via background subtraction. Small objects are removed. Objects are identified between frames by spatial proximity. If the worm body temporarily splits in two due to tracking errors, this splitting is corrected. Time intervals where the tracked object appears to have an exessively large size are removed as these instances typically correspond to two touching worms or a worm in contact with a dirt particle. Time intervals of continuous tracking are identified. Short intervals are removed. The same worm might appear in multiple tracking intervals if the tracking was interrupted (e.g. due to a collision of two worms). Tracking intervals corresponding to the same individual are linked by user input. For each continuous tracking interval a h5-file is generated, containing the recording cropped to the worm body. The midline of the worm (i.e. skeleton) is extracted. Finally, the skeleton data is combined in one file for all the worms and all the time points.
  As a last step, the known diameter of the petri dish is used to extact the conversion factor between pixels and millimeters. 
  

  ## Other scripts
  Besides the main pipeline, we also provide additional scripts.
  * SaveTiffAsH5.m : allows to convert a specified folder of tiff-files into a h5 files.

