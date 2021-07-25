# Welcome to the IPGlasmaFramework wiki!

# Installation and Compilation

To properly compile the code packages, you need to have the following libraries installed on your computer,

* cmake
* gcc
* FFTW
* hdf5
* openMPI
* python3

After download the code package, you can go to `codes` folder and run the following bash scripts,

```
./get_code_packages.sh
./compile_code_packages.sh
```

Once the scripts finish, you are good to go!

# Run simulations

Once you successfully compile all the code packages, you can start simulations with the python script `generate_jobs.py` in the root directory of the code repository. You can type `./generate_jobs.py --help` to get help messages.

## Test Run

To begin with a test run, you can try

```
./generate_jobs.py -par parameters_dict_user_IPGlasma.py
```
The python script will generate a `playground` folder, where simulations will take place. You can then go to `playground/event_0` and start a simulation by `bash submit_job.pbs`. The test run simulation will run one IPGlasma event for p+p collisions at $\sqrt{s} = 75$ GeV and the output Wilson line information will be fed to the `subnucleondiffraction` code to compute the coherent and incoherent cross-section for diffractive $J/\Psi$ production in e+p collisions at 75 GeV.


# Run simulations with Docker/Singularity

To run simulations with Docker/Singularity container, one can start with the cheat sheet in `docker/README.md` file.

