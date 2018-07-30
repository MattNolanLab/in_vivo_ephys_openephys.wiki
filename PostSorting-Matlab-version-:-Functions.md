# PostSorting functions (Matlab)

### Mountainsort calls: 

`function PostClusteringAuto(SortingComputer)` in PostClusteringAuto.m 

### Called functions in PostClusteringAuto : 

find_input_parameters

copy_mda_files_to_server

get_acq_system_and_pixel_ratio

CreateFolders

set_subplots_for_figure

get_session_name - get session name from the directory name

get_position_data

get_time_stamps_and_light_pulses

separate_tetrodes

get_spike_data

trim_spiking_data_to_length_of_original_data

get_real_time_timestamps_for_spikes

remove_position_data_during_light_stimulation

get_running_speed

process_cell

copy_snippet_data_to_server

copy_data_to_server

try_to_copy_data


# PostSorting functions (python)


initialize_parameters

process_position_data

process_light_stimulation

fill_data_frame

sync_data

output_cluster_scores

make_plots

create_folders_for_output

post_process_recording

make_plots

make data frames : 

PostSorting.load_firing_data.create_firing_data_frame

PostSorting.open_field_spatial_firing.process_spatial_firing

PostSorting.open_field_firing_maps.make_firing_field_maps