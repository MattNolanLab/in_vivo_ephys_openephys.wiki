The analysis is designed to run on a linux sorting computer. The main script monitors a designated folder (nolanlab/to_sort/recordings) on the computer, and calls all processing scripts if users put recordings in this folder (and added a copied.txt file as well to indicate that copying is complete).

Another option is to add a text file with a list of folders on the server that the script will copy when the 'priority' sorting folder is empty.


(1) OpenEphys continuous files are converted to mda format (in Python) both tetrode by tetrode (4 files) and all 16 channels together into one mda file. The folder structure required by MountainSort (MS) is created in this step, dead channels are removed.

(2) MountainSort (MS) is called (via a shell script written by the previous Python step) to perform spike sorting in the mda files, and saves the results in the local folder

(3) Matlab is called and post-processing is done. This makes plots of firing fields, light stimulation plots depending on the data, and saves the output on the lab's server based on a parameter file that's saved by the user in the original recording folder.

![image](https://user-images.githubusercontent.com/16649631/43050846-7988ff56-8e07-11e8-8f01-3b96ffd6278c.png)




