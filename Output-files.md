# Outputs of post-clustering matlab script
These are uploaded to the lab's datastore and saved in the folder of the specific recording.

## Firing times and snippets
> Firings0 - This is for the dataset where all channels are whitened together and then tetrodes are sorted separately

> Firings1 - This is when tetrodes are whitened separately and the sorted separately

http://mountainsort.readthedocs.io/en/latest/first_sort.html?highlight=output%20file

These are matlab files, created by the post-processing matlab script.

## Spreadsheet containing high level information on clusters

> datasave_all

> datasave_separate

------------------------------------------------------------------------------------------------------------------------
# Outputs of Makedatasheet curation script
This script runs on a folder that may contain multiple recording folders, and saves its output to the highest level.

> data_all.csv - this is based on tetrode data where all channels were whitened together

> data_separate.csv - this is based on tetrode data that was whitened tetrode by tetrode

In these spreadsheets, each row represents a cluster. In the next section, I will define what the columns of this spreadsheet are.

**animal** - name of animal taken from the first part of the folder name, [M6]

**day** - date of the recording based on folder name, [12/03/2018]

**tetrode** - ID of tetrode where the cluster was recorded, [3]

**cluster** - ID of cluster on given tetrode and day [10]

**nspikes** - number of spikes that belong to the cluster [278960]

**coverage**
**avgFR**
**maxamplitude**
**maxchannel**
**spikewidth**
**HD_maxFR**
**meanHD**
**r_HD**

### These values are calculated from data when the mouse was stationary
**skaggs**
**sparsity**
**spatialcoherence**
**maxFRspatial**
**gridscore**

### These values are calculated from data when the mouse was not stationary (running)
**skaggsrun**
**sparsrun**
**spatialcoherencerun**
**maxFRspatialrun**
**gridscorerun**

### The following values are related to light stimulation
**lightscoreP**
**lightscoreI**
**lightlatency**
**percentresponse**

**lightscore_p2**
**lightscore_I2**
**lightlatency2**
**percentresponse2**
**lightscore_p3**
**lightscore_I3**
**lightlatency3**
**percentresponse3**
**lightscore_p4**
**lightscore_I4**
**lightlatency4**
**percentresponse4**

**cluster**
**goodcluster**
**firing_rate**
**FRpass**
**isolation**
**isolationpass**
**noiseoverlap**
**noiseoverlappass**
**peakSNR**
**peakSNRpass**
**burstingparent**


_We should consider renaming several of these output files and moving them to a subfolder within the recording folder._
