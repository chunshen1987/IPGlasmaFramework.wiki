# Welcome to the IPGlasmaFramework wiki!

# Installation and Compilation

To properly compile the code packages, you need to have the following libraries installed on your computer,

* [cmake](https://cmake.org)
* [gcc](https://gcc.gnu.org)
* [GSL](https://www.gnu.org/software/gsl/)
* [FFTW](https://www.fftw.org)
* [hdf5](https://www.hdfgroup.org/solutions/hdf5/)
* [openMPI](https://www.open-mpi.org) (Optional)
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

- Download Singularity image,
```
   mkdir -p /public/[UserName]/singularity_repos/
   cd /public/[UserName]/singularity_repos/
   singularity pull ipglasmaframework[_tag].sif docker://chunshen1987/ipglasmaframework:latest
```
Here you need to replace [UserName] with your username. It is a good practice to add a [_tag] to the singularity image file so that one can distinguish different versions of the image files over time.

Note: Please make sure you have a folder `log` under your home directory (`mkdir -p ~/log`) to store the job output and error log files. Without this folder set properly, all the jobs on OSG will *FAIL*.

### Running Simulations

To generate a batch of simulations, you can create a run folder under your home directory

```
    cd ~
    mkdir IPGDiffractionTestRun
    cd IPGDiffractionTestRun
    cp ../IPGlasmaFramework/parameters_dict_user_IPGlasma.py ./
```

You can set parameter values in the `parameters_dict_user_IPGlasma.py` file. Then you can generate the job submission scripts using the script `generate_submission_script.py` under `IPGlasmaFramework/Cluster_supports/OSG`,

```
    python3 ../IPGlasmaFramework/Cluster_supports/OSG/generate_submission_script.py 10 1 1 /public/[UserName]/singularity_repos/ipglasmaframework[_tag].sif parameters_dict_user_IPGlasma.py [JobName]
```
Here you need to replace [UserName] with your username, add [_tag] if there is any, and give a [JobName]. 

The syntax of generate_submission_script.py can be printed out on screen by calling this script without any additional argument,

```
    python3 ../IPGlasmaFramework/Cluster_supports/OSG/generate_submission_script.py

    Usage: generate_submission_script.py Njobs Nevents_per_job SingularityImage ParameterFile jobId [bayesFile]
```

If you have a parameter file for Bayesian Analysis, you can pass it to the script as the last optional argument.

After running this script, two files will be generated `run_singularity.sh` and `singularity.submit`. You can then submit the job to OSG by

```
    condor_submit singularity.submit
```

While the jobs are running, you can type `condor_q` to check the progress.

### Collecting Results

After the jobs finish, you can use the following utility scripts to merge individual hdf5 files into one. It is recommended to perform this merge under the /public/[UserName] folder,

```
    cd /public/[UserName]
    cp ~/IPGlasmaFramework/Cluster_supports/OSG/collect_results.sh .
    cp ~/IPGlasmaFramework/Cluster_supports/OSG/combine_multiple_hdf5.py .
    ./collect_results.sh ~/IPGDiffractionTestRun
```

Here `IPGDiffractionTestRun` represents your job running folder under your home directory. Because you only have 50 GB of disk space under your home directory, you can run the collecting script while the jobs are running. The script will collect the finished events. You can run the same command again later to continue to collect the events together.

After all the simulation events are finished and merged to a single hdf5 file, you can transfer it from OSG to your local computer for final-stage data analysis. You can execute the following command on your *LOCAL* terminal,

```
    scp -pr [UserName]@login04.osgconnect.net:/public/[UserName]/IPGDiffractionTestRun .
```