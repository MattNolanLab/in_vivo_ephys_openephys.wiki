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



## find_input_parameters :

PostClusteringParams.txt is opened:

fid=fopen('home/nolanlab/PycharmProjects/in_vivo_ephys_openephys/PostClustering/PostClusteringParams.txt','r')

Set output path:

outfile=strcat(char(params(2)),',',char(params(3)))
Check whether position data exists and whether there is opto data

OpenField=double(params(4)); % should be 1 if there is position data, else 0
Opto=double(params(5)); % should be 1 if there are 3msec opto-tagging pulses, else 0
get_acq_system_and_pixel_ratio :

set_subplots_for_figure :

Subplot locations for Figure 2 (?), these set the positions for each subplot in the final figures

inputs:

 fig_rows,fig_cols,waveplotstile,postile,ratemaptile,gridcortile,posmaptile,hdpolartile,postilerun,ratemaptilerun,gridcortilerun,posmaptilerun,optoplotstile,optotile,optohisttile,refractoryperiodtile,rasterplottile,thetacorrtile,speedtile
get_position_data :

[post,posx,posy,hd,HDint]= GetPosSyncedCorr(pname,pixel_ratio)
Note: this is different based on HRB or GSQ :

            if any(size(dir('Tracking*'),1))%% if it's Klara's tracking file
                [post,posx,posy,hd,HDint]= GetPosSyncedCorr(pname,pixel_ratio);
            elseif any(size(dir(posnameTiz),1))
                if GSQ==1%% bonsai George Square
                    [post,posx,posy,hd,HDint]= GetPosSynced(pname,pixel_ratio);
                else
                    [post,posx,posy,hd,HDint]= GetPosSyncedCorr(pname,pixel_ratio);
