MADHATv2.1 was tested using Python 3.11.13, and requires the [NumPy](https://numpy.org/) (1.23.5 or compatible), and [SciPy](https://scipy.org/) (1.13.1 or compatible) libraries in order to run. Using pip to install these libraries in a compatible Python environment should work, or follow the steps below to set up a virtual environment.

1. Install miniconda or mamba (mamba typically resolves faster):
    - Visit the website https://conda.io/en/latest/miniconda.html
    - Choose the version for Python 3.11
    - Follow the [installation instructions](https://conda.io/projects/conda/en/latest/user-guide/install/) for your operating system:
            - [Linux](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)
            - [macOS](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html)
    - For mamba, visit the website (https://mamba.readthedocs.io/en/latest/index.html)
    - If using mamba, replace conda with mamba in the following steps
2. Download the environment.yml file
3. Add the conda-forge channel
    - `conda config --add channels conda-forge`
4. Create the environment.
    - `conda env create -f environment.yml`
5. Activate the environment. - `conda activate madhat`
6. Clone the git repo `git clone https://github.com/MADHATdm/MADHATv2.git`
7. Move into the directory with the git repo
	`cd MADHATv2`