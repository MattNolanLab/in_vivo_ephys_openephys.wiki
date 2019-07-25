## Improving documentation

Please submit issues if you find columns in the spatial_firing or position data frames that are not described on this wiki. These will be removed or documentation will be added.


## Adding new functions to the post-sorting code

Write functions that operate on the spatial_firing or position data frames (see [open field post sorting documentation](https://github.com/MattNolanLab/in_vivo_ephys_openephys/wiki/open-field-post-sorting-(Python)) and are able to accept a data frame from one session or a combined data frame from multiple sessions.

(1) Calculate the value(s) you would like to add for each row of the df.

(2) Create a new column in spatial_firing with a meaningful name (for example: position_x_cm) that isn't a duplicate of any existing columns.

(3) Document what you added and add here  [open field post sorting documentation](https://github.com/MattNolanLab/in_vivo_ephys_openephys/wiki/open-field-post-sorting-(Python) or write a description in your pull request so we can add it. I will not accept pull requests without some form of documentation of what's added to the data frame.

(4) Add your function to a new file in the PostSorting folder and submit a pull request.

(5) If you're also adding plots to visualize the new thing you added, please add the plotting function to PostSorting/make_plots.py or to PostSorting/open_field_make_plots.py

Have a discussion in the lab (or submit a github issue) about whether your plot should be added to the combined figure or just as a new folder in Figures.

(6) Delete your branch if it's merged and you don't need it anymore.

--------------------------------------------------------------------------------------------
For example:

    def your_function(spatial_firing):

        new_cell_metrics = []

        for index, cell in spatial_firing.iterrows():

            score = calculate_new_cell_metric()

            new_cell_metrics.append(score)

        spatial_firing['new_interesting_metric'] = new_cell_metrics

        return spatial_firing  # this has the new column


example documentation: new_interesting_measure is a measure of some spatial firing property of the cell (add references if psosible), it is given in meters.


## Adding new tags to the parameter file

(1) Decide on a good descriptive name that doesn't exist yet (check 'User guide for using the sorting computer')

(2) Add implementation to process_running_parameter_tag() in post_process_sorted_data.py

(3) Add the tag to parameters (so you can check whether the tag exists later on)

(4) Implement changes in the code if your tag is in the parameters.txt file

(5) Make sure to add the tag to the parameters file of the recordings that need to have it.


Thank you!