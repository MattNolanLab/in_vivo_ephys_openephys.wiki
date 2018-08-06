## Introduction

## Structure of dataframes

The spatial data frame contains processed data describing the position of the animal in the virtual reality. The columns are organized as follows:

**vr_spatial_data (name of the df in the main code)**

synced_time : arrays of time in seconds, synchronized with the ephys data

position_cm : arrays of x coordinates of position of animal in virtual track in cm

trial_number : arrays of the current trial number

trial_type : arrays of the current trial type (beaconed, non beaconed, probe)

speed : speed of animal (cm/s)
