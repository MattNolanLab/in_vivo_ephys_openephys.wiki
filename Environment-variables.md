## SERVER_PATH_FIRST_HALF
Set a custom server path.

Example: `SERVER_PATH_FIRST_HALF='/tmp/ActiveProjects/'`


## SINGLE_RUN
Quit after processing a single recording. 

If an error is encountered whilst processing a recording, the pipeline will exit with a non-zero exit code. 

Any value that is truthy will enable this setting.

Example: `SINGLE_RUN='true'`


## HEATMAP_CONCURRENCY
Set a custom concurrency value for the code in `open_field_firing_maps.py`.

This is useful for platforms that have poor support for running parallel code using OpenMP or where the auto-detected CPU count is not suitable. See extra detail in [282f491](https://github.com/MattNolanLab/in_vivo_ephys_openephys/commit/282f4917335b8131596d12338af7c7351cbd96dc)

Example: `HEATMAP_CONCURRENCY=1`