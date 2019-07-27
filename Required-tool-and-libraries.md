1. Install [miniconda 64-bit](https://docs.conda.io/en/latest/miniconda.html). It is required to have a 64-bit machine. Miniconda is useful to manage Python libraries and environments.
2. Create 'arcdap' environment: `conda create --name arcdap`
3. Activate 'arcdap' environment:`conda activate arcdap`
4. Install JupyterLab: `conda install -c conda-forge jupyterlab`
5. Install Python interface to CDO: `pip install cdo --user`. This method will install an older version of CDO. At the time of writing, CDO-1.5.3). Using `conda install -c conda-forge python-cdo` will install an even older version of CDO (1.3.6).
6. If the most recent version of CDO is required, download the latest from the [website](https://code.mpimet.mpg.de/projects/cdo/files) and compile from source code (advanced users only).
7. Install PyNIO and PyNGL: 

