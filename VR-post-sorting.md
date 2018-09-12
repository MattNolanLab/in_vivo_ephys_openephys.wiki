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

* time_ms : arrays of time in seconds, synchronized with the ephys data
* position_cm : arrays of x coordinates of position of animal in virtual track in cm, synchronized with the ephys data
* trial_number : arrays of the current trial number, synchronized with the ephys data
* trial_type : arrays of the current trial type (beaconed, non beaconed, probe), synchronized with the ephys data
* velocity : instant velocity of animal (cm/s), synchronized with the ephys data
* speed : speed of animal averaged over 200 ms (cm/s), synchronized with the ephys data
* stops : whether an animal has stopped (0/1 : no/yes), synchronized with the ephys data
* filtered_stops : stops within 1 cm of each other are removed 
* stop_times : array of times which the animal has stopped


**spike_data**
_(this is the name of the df in the main code)_

* session_id : name of main recording folder (example: M5_2018-03-06_15-34-44_of)
* cluster_id : id of cluster within session (1 - number of clusters)
* tetrode : id of tetrode within session (1 - 4)
* primary_channel : channel where the event was detected on (1 - 4)
* firing_times : array of all firing event times that belong to cluster from the vr (in sampling points)


## spatial data

* time_ms : arrays of time in seconds, synchronized with the ephys data

Sampling rate of data is 30kS/second : time is calculated by dividing the index of the data frame (sampling points) by 30. 

    position_data['time_ms'] = position_data['x_position_cm'].index/30 # convert sampling rate to time (ms) by dividing by 30

* position_cm : arrays of x coordinates of position of animal in virtual track in cm, synchronized with the ephys data

Raw position is in 100_ADC2.continuous. This channel is set in parameters:

    prm.set_movement_channel('100_ADC2.continuous')

Raw position is loaded:

    file_path = recording_folder + '/' + prm.get_movement_channel()
    recorded_location = open_ephys_IO.get_data_continuous(prm, file_path)

Raw position is converted to cm. First, min and max of recorded location values are found, and the track length:

    recorded_startpoint = min(recorded_location)
    recorded_endpoint = max(recorded_location)
    recorded_track_length = recorded_endpoint - recorded_startpoint

Then, recorded track length is divided by the track length in cm to obtain the unit of recorded track length that represents 1 cm:

    distance_unit = recorded_track_length/prm.get_track_length()  # Obtain distance unit (cm) by dividing recorded track length to actual track length

Location in cm is then calculated :

    location_in_cm = (recorded_location - recorded_startpoint) / distance_unit
