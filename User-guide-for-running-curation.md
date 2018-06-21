(1) Install MATLAB on your computer. It should be version R2016b. The University's website has instructions on how to do this.

(2) Download/clone (look up git clone) the whole analysis repository onto your computer.

(3) Open your MATLAB, and navigate to the folder that has all the analysis code. It will have in_vivo_ephys_openephys in its name.

(4) Right click on that folder on the left side of your screen an 'add folder and subfodlers to path' - this adds this folder to the matlab path, so it'll look for scripts in there when you try to run it.

(5) Navigate to the folder that has all the recording folders that you want to curate. (So not in the actual recording folder that has all the ephys files, but one level up.) _Note that the current version of the script (21/6/2018) cannot handle folders that don't end like_ __of send a pull request if you fix that, please! Otherwise, you need to rename the folders._

(6) Type Makedatasheet in the command line (middle)

This should run on all the recording folders in the folder you navigated to.

**TLDR Install matlab R2016b, add analysis code to matlab path, and run Makedarasheet from folder that has all recording folders**

