# Welcome to the IPGlasmaFramework wiki!

# Installation and Compilation

To properly compile the code packages, you need to have the following libraries installed on your computer,

* [cmake](https://cmake.org)
* [gcc](https://gcc.gnu.org)
* [GSL](https://www.gnu.org/software/gsl/)
* [FFTW](https://www.fftw.org)
* [hdf5](https://www.hdfgroup.org/solutions/hdf5/)
* [openMPI](https://www.open-mpi.org)
* [python3](https://www.python.org/downloads/)

After download the code package, you can go to `codes` folder and run the following bash scripts,

```
./get_code_packages.sh
./compile_code_packages.sh
```

Once the scripts finish, you are good to go!

# Run simulations

Once you successfully compile all the code packages, you can start simulations with the python script `generate_jobs.py` in the root directory of the code repository. You can type `./generate_jobs.py --help` to get help messages.

```
./generate_jobs.py --help
usage: generate_jobs.py [-h] [-w] [-c] [-n] [-n_ev] [-n_th] [-par] [-b] [-id] [-seed] [--copy]

⚛ Welcome to the IPGlasmaFramework

optional arguments:
  -h, --help            show this help message and exit
  -w , --working_folder_name 
                        working folder path (default: playground)
  -c , --cluster_name   name of the cluster (default: local)
  -n , --n_jobs         number of jobs (default: 1)
  -n_ev , --n_events    number of events per job (default: 1)
  -n_th , --n_threads   number of threads used for each job (default: 1)
  -par , --par_dict     user-defined parameter dictionary file (default: parameters_dict_user.py)
  -b , --bayes_file     parameters from bayesian analysis (default: )
  -id , --OSG_process_id 
                        OSG job process id number (default: 0)
  -seed , --random_seed 
                        Random Seed (-1: according to system time) (default: -1)
  --copy
```

## Test Run

To begin with a test run, you can first generate a test run folder,

```
./generate_jobs.py -par parameters_dict_user_IPGlasma.py
```
The python script will generate a `playground` folder, where simulations will take place. To start the test run simulation, you can use the following commends,
```
cd playground/event_0
bash submit_job.pbs
```
The test run simulation will run one IPGlasma event for p+p collisions at $\sqrt{s} = 75$ GeV and the output Wilson line information will be fed to the `subnucleondiffraction` code to compute the coherent and incoherent cross-section for diffractive $J/\Psi$ production in e+p collisions at 75 GeV.

## Results and Post-simulation Analysis

After the simulations finish, the results from `subnucleondiffraction` will be saved in individual hdf5 files for every simulation event. In the `utilities` folder, there are a few useful scripts to combine individual hdf5 files into one. To perform this post-simulation clean-up, you can run the bash script `collect_events.sh ResultsFolder StoreFolder`. 

In order to obtain the final event-averaged results for the diffractive $J/\Psi$ production in e+p collisions, one can run the script `compute_dsigma_dt.py` on the collected hdf5 file. This python script will perform event-average for all the events in the hdf5 file.

## Hooking Bayesian Analysis

The job generation script supports modifying the model parameter through an external file with the option `--bayes_file`. This feature enables to automatic change of model parameters in the massive simulation setups. 

# Run simulations with Docker/Singularity

To run simulations with Docker/Singularity container, one can start with the cheat sheet in `docker/README.md` file.

## Run IPGlasmaFramework in a docker container

You can launch a docker container for the IPGlasmaFramework by,
```
docker run -it --rm --name myIPGlasma chunshen1987/ipglasmaframework:latest
```
The option `--rm` will automatically delete the container after you exit the container. If you want to keep the container for future use, you can run the commend without this option.

## Using IPGlasmaFramework via Singularity

In a Linux environment or computing cluster, simulations in the container can be performed with the Singularity. Starting from scratch, we need to create a singularity image from the official IPGlasmaFramework Docker image,
```
singularity pull docker://chunshen1987/ipglasmaframework:latest
```
This command will create a Singularity image file `ipglasmaframewor_latest.sif`. Once we have this image file, we can launch enter the container environment by
```
singularity run ipglasmaframework_latest.sif
```

## Run simulations on the Open Science Grid (OSG)

On OSG, simulations are most efficiently performed through the Singularity container. Please follow the previous instructions to setup simulations. Useful scripts for job submission are available under `Cluster_supports/OSG`.

Once you log on to the OSG, you can do the following steps to setup the framework,

- Download the IPGlamsaFramework, `git clone https://github.com/chunshen1987/IPGlasmaFramework`

- Download Singularity image, `singularity pull ipglasmaframework_latest.sif docker://chunshen1987/ipglasmaframework:latest`

Please make sure you have a folder `log` under your home directory to store the job output and error log files. Without this directory set properly, all the jobs on OSG will fail to finish.

To generate a batch of simulations, you can create a run folder, `mkdir IPGDiffraction_test`. After you go into the folder `IPGDiffraction_test`, you need to copy the parameter file from the `IPGlasmaFramework`,

```
    cp ../IPGlasmaFramework/parameters_dict_user_IPGlasma.py ./
```

Then you can generate the job submission scripts using the script `generate_submission_script.py` under `IPGlasmaFramework/Cluster_supports/OSG`,

```
    python3 ../IPGlasmaFramework/Cluster_supports/OSG/generate_submission_script.py

    Usage: generate_submission_script.py Njobs Nevents_per_job SingularityImage ParameterFile jobId [bayesFile]
```

If you have a parameter file for Bayesian Analysis, you can pass it to the script as the last optional argument. Following the instructions, you can generate the job submission script with

```
    python3 ../IPGlasmaFramework/Cluster_supports/OSG/generate_submission_script.py 10 5 ../singularity_repos/ipglasmaframework_latest.sif parameters_dict_user_IPGlasma.py 0
```

After running this script, two files will be generated `run_singularity.sh` and `singularity.submit`. You can then submit the job to OSG by

```
    condor_submit singularity.submit
```