# PostSorting Matlab version : Functions

## Example on how inputs and outputs are described : 

`[errormessage, sessionid] = get_session_name(SortingComputer)`

Is equal to 

`get_session_name`

inputs = `SortingComputer`

outputs = `errormessage, sessionid`

## Functions in PostSorting (Matlab version)

Mountainsort calls: 

`function PostClusteringAuto(SortingComputer)` in PostClusteringAuto.m 

A list of called functions within this function is listed below.

`PostClusteringAuto`

inputs: `SortingComputer`


`find_input_parameters`

outputs: `errormessage, outfile, OpenField, Opto`


`get_acq_system_and_pixel_ratio`

outputs = `GSQ, Axona, pixel_ratio`


`set_subplots_for_figure()`

outputs = `fig_rows, fig_cols, waveplotstile, postile, ratemaptile, gridcortile, posmaptile, hdpolartile, postilerun, ratemaptilerun, gridcortilerun, posmaptilerun, optoplotstile, optotile, optohisttile, refractoryperiodtile, rasterplottile, thetacorrtile, speedtile`


`get_session_name`

inputs : `SortingComputer`

outputs : `errormessage, sessionid`


`get_position_data`

inputs : `OpenField, Axona, GSQ, pixel_ratio`

outputs : `errormessage,OpenField,post,posx,posy,hd,HDint`


`get_time_stamps_and_light_pulses`

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage, spikeind, tetid, cluid, waveforms, numclu] = get_spike_data(separate_tetrodes, electrodes, SortingComputer)

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage, tetid, cluid, waveforms, spikeind] = trim_spiking_data_to_length_of_original_data(tetid, spikeind, timestamps, cluid, waveforms, separate_tetrodes)

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[total_time, spiketimes] = get_real_time_timestamps_for_spikes(timestamps, spikeind);

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[posx, posy, hd, HDint, post] = remove_position_data_during_light_stimulation(OpenField, Opto, posx, posy, post, LEDons, hd, HDint)

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage, speed, posxrun, posyrun, postboundary, sampling_rate] = get_running_speed(OpenField, separate_tetrodes,posx,posy,post,pixel_ratio,speed_cut);

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


process_cell(separate_tetrodes, i, spiketimes, cluid, tetid, waveforms,OpenField,postboundary,post,posx,posy,hd,posxrun,posyrun,speed, fig_rows, fig_cols, waveplotstile,total_time,rasterplottile,refractoryperiodtile, thetacorrtile,postile,pixel_ratio,ratemaptilerun,posmaptilerun, ratemaptile,posmaptile,postilerun,speed_cut,gridcortile,gridcortilerun, hdpolartile,speedtile,sampling_rate,Opto,LEDons,LEDoffs,optotile,GSQ, optohisttile,optoplotstile,sessionid,format)

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage] = copy_snippet_data_to_server(SortingComputer,separate_tetrodes,outfile);

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage] = copy_data_to_server(SortingComputer, outfile);

inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`


[errormessage] = try_to_copy_data(outfile);
inputs : `Opto `

outputs : `errormessage, LEDons, LEDoffs, timestamps, Opto`
