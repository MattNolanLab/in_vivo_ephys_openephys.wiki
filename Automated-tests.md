# Automated tests


## Adding new dependencies

If you need to add new dependencies (e.g. pip/conda packages or system-level packages) then edit the [_Dockerfile_](https://github.com/MattNolanLab/in_vivo_ephys_openephys/blob/master/Dockerfile) to add these. An example is shown in [this commit](https://github.com/MattNolanLab/in_vivo_ephys_openephys/commit/b7c5dd29bed6cab215cb30f85ce0030bd00e475c).

**Note**: only add dependencies after the line that says _Add new dependencies after here_. This is just because the contents above that line are cached, and editing anything above there will cause the Docker image to be rebuilt, making the tests take much longer.