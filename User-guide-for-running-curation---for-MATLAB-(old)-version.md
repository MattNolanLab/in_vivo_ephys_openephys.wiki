This step can only be done if your sorting successfully finished. You can run this on the server, there's no need to download the folders. The output of this step is a .csv file with high level information on each cluster, such as quality and scores. The script also reorganizes your figures into accepted and rejected folders based on whether they passed curation thresholds or not.
There is some explanation on the values found in the csv file [here.](https://github.com/MattNolanLab/in_vivo_ephys_openephys/wiki/Output-files)


(1) Install MATLAB on your computer. It should be version R2016b. The University's website has [instructions](https://www.ed.ac.uk/information-services/computing/desktop-personal/software/main-software-deals/matlab) on how to do this.

(2) Download/clone (look up git clone) the whole analysis repository onto your computer.

(3) Open your MATLAB, and navigate to the folder that has all the analysis code. It will have in_vivo_ephys_openephys in its name.

(4) Right click on that folder on the left side of your screen an 'add folder and subfodlers to path' - this adds this folder to the matlab path, so it'll look for scripts in there when you try to run it.

(5) Navigate to the folder that has all the recording folders that you want to curate. (So not in the actual recording folder that has all the ephys files, but one level up.) _Note that the current version of the script (21/6/2018) cannot handle folders that don't end like_ __of send a pull request if you fix that, please! Otherwise, you need to rename the folders._

(6) Type Makedatasheet in the command line (middle)

This should run on all the recording folders in the folder you navigated to.

**TLDR Install matlab R2016b, add analysis code to matlab path, and run Makedarasheet from folder that has all recording folders**

