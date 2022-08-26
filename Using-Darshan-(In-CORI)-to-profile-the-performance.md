The basic information of this project is given here: [README](https://github.com/physnerds/gpu-data-models/tree/patch-v1r1p1).

### Running the DARSHAN Profiler (in CORI) to evaluation the performance analysis:

A detailed information on running the DARSHAN profiler in the CORI machine is given here: [DARSHAN](https://docs.nersc.gov/tools/performance/darshan/).

We want to profile both the HDF5 related calls along with the POSIX and (in the future) MPI-IO calls. Hence, use the 3.3.1-hdf5.

`$module swap darshan/3.3.1-hdf5`

`$ LD_PRELOAD="$DARSHAN_BASE_DIR/lib/libdarshan.so" ./getdunehdf5`

Log files live here: `/global/cscratch1/sd/darshanlogs/` with directory structure as year/month/day/

To get the performance summary plots

`$ module load texlive` 

`$ darshan-job-summary.pl $LOGFILE`





