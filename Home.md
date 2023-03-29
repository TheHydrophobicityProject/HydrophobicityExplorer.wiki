Welcome to the HydrophobicityExplorer Installation

General Steps

This project uses conda to manage dependencies. You can install this package through conda or using git.

First:
Install conda using the [official guide](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

Then, if you are using Windows, follow the additional steps for that operating system. For other Linux or [windows subsystem for linux](https://docs.microsoft.com/en-us/windows/wsl/about), just open a terminal. Windows users should press the Windows Key, then search for and open Anaconda Prompt.
Install with conda

    Create the environment and install the dependencies. You may replace the argument after -n with any environment name you wish.
    conda create -c conda-forge -c scohenjanes -n mhp-env mhp

    Activate the environment
    conda activate mhp-env

Install with Git
Extra Step For Windows

    Install [git for Windows](https://git-scm.com/download/win)

Steps For All Users

    Clone the repository
    git clone https://github.com/scohenjanes5/MHP.git

    Set up the conda environment
    conda create -c conda-forge -n mhp-env rdkit scipy

    Allow conda to install the dependencies

    Activate the environment
    conda activate mhp-env

    Install the package locally
    python3 PATH/TO/INSTALL/setup.py install