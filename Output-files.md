# Outputs of post-clustering matlab script
These are uploaded to the lab's datastore and saved in the folder of the specific recording.

## Firing times and snippets
> Firings0 - This is for the dataset where all channels are whitened together and then tetrodes are sorted separately

> Firings1 - This is when tetrodes are whitened separately and the sorted separately

http://mountainsort.readthedocs.io/en/latest/first_sort.html?highlight=output%20file

These are matlab files, created by the post-processing matlab script.

## Spreadsheet containing high level information on clusters. This is used by Makedatasheet later on.

> datasave_all.mat

> datasave_separate.mat

------------------------------------------------------------------------------------------------------------------------
# Outputs of Makedatasheet curation script
This script runs on a folder that may contain multiple recording folders, and saves its output to the highest level. It uses Firings0 and Firings1 files saved by the post-clustering script

> data_all.csv - this is based on tetrode data where all channels were whitened together

> data_separate.csv - this is based on tetrode data that was whitened tetrode by tetrode

In these spreadsheets, each row represents a cluster. In the next section, I will define what the columns of this spreadsheet are.

### Basic session information and IDs
**animal** - name of animal taken from the first part of the folder name, [M6]

**day** - date of the recording based on folder name, [12/03/2018]

**tetrode** - ID of tetrode where the cluster was recorded, [3]

**cluster** - ID of cluster on given tetrode and day [10]

**nspikes** - number of spikes that belong to the cluster [278960]

**coverage** - percentage of the surface area of the open field arena that the animal covered during the exploration

The arena is binned to 2.5 cm * 2.5 cm squares, and then based on the position information, the percentage of bins visited by the animal is calculated.

**avgFR** - average firing rate

The total number of spikes (within the cluster) is divided by the total recording time.

### Waveform data
**maxamplitude** - This is the highest out of the 4 average amplitudes of the tetrode

**maxchannel** - the channel of the tetrode (1-4) that has the highest average amplitude

**spikewidth** - peak-trough of mean waveform, the mean is taken from the channel with the highest amplitude spike (given in number of samples)

### Head-direction data
_These are calculated in plothd.m and polat_hist.m and definitely need double checking_

**HD_maxFR** - maximum firing rate of the cell among firing rates calculated for each angle the animal's head can face

**meanHD** - the mean direction the animal was facing

**r_HD** - radius of inner firing histogram at max? this would represent how much the mouse was facing that way

### These values are calculated from data when the mouse was stationary
**skaggs**  ??

**sparsity** - script says : 'Warning this may all be incorrect' - quantifies how spatially sparse the firing of the cell is
Jung et. al. 1994 J Neurosci.


**spatialcoherence**

**maxFRspatial**

**gridscore**

### These values are calculated from data when the mouse was not stationary (running)
**skaggsrun**

**sparsrun**

**spatialcoherencerun**

**maxFRspatialrun**

**gridscorerun**


### The following values are related to light stimulation - this is expecting 100 3 ms long pulses
**lightscoreP**

**lightscoreI**

**lightlatency**

**percentresponse**

#### The same is calculated for the second set of 100 pulses

**lightscore_p2**
**lightscore_I2**
**lightlatency2**
**percentresponse2**

#### This is for a 50Hz stimulation protocol (100ms on, 3ms pulses, 100ms off)
**lightscore_p3**

**lightscore_I3**

**lightlatency3**

**percentresponse3**

#### This is for a 50Hz stimulation protocol (200ms on, 3ms pulses, 200ms off)
**lightscore_p4**

**lightscore_I4**

**lightlatency4**

**percentresponse4**

### These are calculated by the curation script

**cluster** - cluster ID is repeated for readability

**goodcluster** - 1 if the cluster passed curation criteria, 0 if not

**firing_rate** - average firing rate repeated for readability

**FRpass** - 1 if the firing rate it high enough for analysis, 0 if not

**isolation**

**isolationpass** - 1 if cluster passed isolation criteria, 0 otherwise

**noiseoverlap**

**noiseoverlappass**  - 1 if cluster passed noise overlap criteria, 0 otherwise

**peakSNR**

**peakSNRpass** -  - 1 if cluster passed peak signal to noise criteria, 0 otherwise

**burstingparent**


_We should consider renaming several of these output files and moving them to a subfolder within the recording folder._
