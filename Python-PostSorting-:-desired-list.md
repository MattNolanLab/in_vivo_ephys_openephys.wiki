# Scores

## Below scores based on movement or stationary
### Basic session information

1. animal - name of animal taken from the first part of the folder name, [M6]

2. day - date of the recording based on folder name, [12/03/2018]

3. tetrode - ID of tetrode where the cluster was recorded, [3]

4. cluster - ID of cluster on given tetrode and day [10]

5. nspikes - number of spikes that belong to the cluster from the whole session [278960]

6. coverage - percentage of the surface area of the open field arena that the animal covered during the exploration

7. The arena is binned to 2.5 cm * 2.5 cm squares, and then based on the position information, the percentage of bins visited by the animal is calculated.

8. avgFR - average firing rate


### Waveform information

1. maxamplitude - This is the highest out of the 4 average amplitudes of the tetrode

2. maxchannel - the channel of the tetrode (1-4) that has the highest average amplitude

3. spikewidth - peak-trough of mean waveform, the mean is taken from the channel with the highest amplitude spike (given in number of samples)

### Head direction data

1. Parameters hd : is a vector calculated in readBonsai for each unit of time as the angle (degrees) of the line between two beads attached to the headstage. It is an output from get_position_data, which extracts it from the raw data with GetPostSyncedCorr, which uses readBonsai to extract data. Bonsai records positions of two beads on the headstage of the animal. spkhd = is a vector of values of hd for times when the cell fired. sampling_rate = the sampling rate. subplots = indicates coordinates on the output figure where subplots should go.

2. frh_hd is calculated from frh, which is the polar histogram of the heading direction corresponding to firing of each spike normalized to the overall distribution of heading directions. It's the heading direction (degrees) at which the firing rate is maximal.

3. meandir_hd is the same as frh_hd.

4. r_hd is the radius of the preferred head direction.

5. HD_maxFR - maximum firing rate of the cell among firing rates calculated for each angle the animal's head can face. This is calculated by dividing the polar histogram of spikes of the cluster by the polar histogram of how much time the animal spent looking each way (spike_hist/head_dir_hist). Firing rate is given in Hz (1/s) This is called frh_hd in plothd.m

6. meanHD - the mean direction the animal was facing when the cell fired. This is the 'preferred direction'. It is given in degrees. This is called meandir_hd in plothd.m

7. r_HD - radius of head-direction histogram when the cell fired at preferred direction. This represents how much the mouse was facing that way while the cell fired relative to the whole recording session. x and y components of the firing vectors in the polar plot are calculated (sin and cos alpha are used in a unit circle). All x and y components of the polar plot are added together normalized to firing rate, and then 'r' is calculated by applying the Pythagorean theorem. This number is between 0 and 1, the higher the more direction specific the firing.


# Figures

1. 
2.
3. 