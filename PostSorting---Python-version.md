The Python version of the post-clustering analysis runs after MountainSort, and uses the Bonsai, OpenEphys, and MountainSort outputs to analyze the sorted data. This is currently implemented only for open field sessions. Two data frames are constructed, one for the session, and one for the clusters.

New analysis code should be added in a way that uses these data frames. If analyses require access to raw data, then a processing step should be used to add the required data to the data frames. Results of subsequent analyses should be added into these data frames as new columns. For instance, if we implement calculating the grid score of cells, this should be a new column in the data frame that contains information on clusters. 

The 'session' data frame contains processed data describing the position and head-direction of the animal. Each row is data from one session. The columns are organized as follows:

**synced_spatial_data** 
_(this is the name of the df in the main code)_

* synced_time : time in seconds, synchronized with the ephys data
* position_x : x coordinate of position of animal in arena in cm
* position_y : y coordinate of position of animal in arena in cm
* position_x_pixels : x coordinate of position of animal in arena in pixels
* position_y_pixels : y coordinate of position of animal in arena in pixels
* hd : head-direction of animal in degrees
* speed : speed of animal

The 'clusters' data frame contains data for each cluster and their spatial firing. Each row is a cluster. The columns are organized as follows:

**spatial_firing**
_(this is the name of the df in the main code)_

* session_id : name of main recording folder (example: M5_2018-03-06_15-34-44_of)
* cluster_id : id of cluster within session (1 - number of clusters)
* tetrode : id of tetrode within session (1 - 4)
* primary_channel : channel where the event was detected on (1 - 4)
* firing_times : array of all firing event times that belong to cluster from the open field exploration (in sampling points)
* firing_times_opto : array of firing events from the opto tagging part of the recording (in sampling points)
* position_x : x coordinate of position of animal in arena in cm corresponding to each firing event from the exploration
* position_y : y coordinate of position of animal in arena in cm corresponding to each firing event from the exploration
* position_x_pixels : x coordinate of position of animal in arena in pixels corresponding to each firing event from the exploration
* position_y_pixels : y coordinate of position of animal in arena in pixels corresponding to each firing event from the exploration
* hd : head-direction of animal in degrees corresponding to each firing event from the exploration
* firing_maps : binned data array for each cluster with firing rate maps



