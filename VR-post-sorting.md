## Introduction

## parameters 

Specific parameters need to be set for the vr analysis environment. 


* **stop_threshold** this is the value in which the animals speed has to drop below for a stop to be extracted (<0.7 cm/second)

* **movement_channel** this is the pin on the DAQ which has the movement of the animal along the track

* **first_trial_channel** this is the first pin on the DAQ which has the trial type information 

* **second_trial_channel** this is the first pin on the DAQ which has the trial type information 


## Structure of dataframes

The spatial data frame contains processed data describing the position of the animal in the virtual reality. The columns are organized as follows:

**vr_spatial_data (name of the df in the main code)**

synced_time : arrays of time in seconds, synchronized with the ephys data

position_cm : arrays of x coordinates of position of animal in virtual track in cm

trial_number : arrays of the current trial number

trial_type : arrays of the current trial type (beaconed, non beaconed, probe)

speed : speed of animal (cm/s)