The figures generated depend on the data available.

Figures will be generated for each cluster identified that passes curation.

**For all data types, Python will plot:**

(1) Waveforms - 50 example waveforms from the cluster are plotted (grey) for each channel on the tetrode on which the event was detected, with an average waveform overlaid (red). The x axis represents number of data samples (30k/sec), and the y axis shows change in voltage in millivolts (mV).
![m5_2018-03-06_15-34-44_of_4_waveforms](https://user-images.githubusercontent.com/16649631/47219071-aa002180-d3a5-11e8-9724-6f43c6563241.png)
(2) 2 autocorrelograms - the first shows time between -10 and 10 milliseconds, the second shows between -250 and 250.
![m5_2018-03-06_15-34-44_of_4_autocorrelogram_10ms](https://user-images.githubusercontent.com/16649631/47219072-aa002180-d3a5-11e8-8c79-5a6a405d341a.png)
![m5_2018-03-06_15-34-44_of_4_autocorrelogram_250ms](https://user-images.githubusercontent.com/16649631/47219075-aa98b800-d3a5-11e8-9313-2a2db02d2294.png)
(3) Spike histograms - plots number of spikes against sampling points in units of 1e7, and firing rate against speed of the animal in cm/s.
![m5_2018-03-06_15-34-44_of_4_spike_histogram](https://user-images.githubusercontent.com/16649631/47219070-aa002180-d3a5-11e8-83e0-5c5ea5389681.png)
![m5_2018-03-06_15-34-44_of_4_speed_histogram](https://user-images.githubusercontent.com/16649631/47219069-aa002180-d3a5-11e8-9d89-5088da63dc14.png)

**For open field data, uses Bonsai tracking data to plot:**

(1) Trajectory of animal (grey) with spikes overlaid (red dots).
![m5_2018-03-06_15-34-44_of_6 0_spikes_on_trajectory](https://user-images.githubusercontent.com/16649631/47219093-bbe1c480-d3a5-11e8-9f53-b84f6ffd3107.png)
(2) Firing rate map - shows firing rate as colour within pixels, and displays maximum firing rate.
![m5_2018-03-06_15-34-44_of_rate_map_6 0](https://user-images.githubusercontent.com/16649631/47219123-cf8d2b00-d3a5-11e8-8710-69e9cb010794.png)
(3) Heat map of animal's coverage of environment.
![heatmap](https://user-images.githubusercontent.com/16649631/47219127-d3b94880-d3a5-11e8-9724-f2da38868616.png)
(4) Head direction - firing rate against direction of head in degrees. Also displays maximum firing rate, preferred head direction, and head direction score.
![m5_2018-03-06_15-34-44_of_hd_polar_6 0](https://user-images.githubusercontent.com/16649631/47219105-c56b2c80-d3a5-11e8-8bdf-c983734c1b91.png)
(5) Head direction with trajectory - shows head direction (-180 to 180 degrees) as colour of spikes on trajectory plot.
![m5_2018-03-06_15-34-44_of_hd_map_6 0](https://user-images.githubusercontent.com/16649631/47219100-c13f0f00-d3a5-11e8-8b94-bd0674889efe.png)



![m5_2018-03-06_15-34-44_of_rate_map_autocorrelogram_5](https://user-images.githubusercontent.com/16649631/47219114-cac87700-d3a5-11e8-8588-91b1608e34f8.png)

