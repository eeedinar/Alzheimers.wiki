#### install [nodejs](https://nodejs.org/en/)

#### install Xcode
`xcode-select --install`

####  install miniforge3 for [arm64 (Apple Silicon)](https://github.com/conda-forge/miniforge#miniforge3)
`cd ~/Downloads` <br />
`sh /Users/bashit.a/Downloads/Miniforge3-MacOSX-arm64.sh ` <br />

#### install homebrew
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` <br />
`nano ~/.zshrc` <br />
`export PATH=$PATH:/opt/homebrew/bin` <br />
`source ~/.zshrc` <br />
`brew install wget cmake` <br />

#### create py38 environment
`conda create -n py38 python=3.8 -y && conda activate py38`

#### install packages check 
(node >=18, npm>=9.5, gcc>= clang version 12.0.0 conda 23.5.0 pip 23.1.2) <br />
`node -v` <br />
`npm -v ` <br />
`gcc -v` <br />
`conda --version` <br />
`pip --version` <br />



#### install conda packages
`conda install -y -c conda-forge scipy h5py hdf5plugin hdf5-external-filter-plugins-lz4 pandas opencv scikit-learn seaborn pypdf2 tifffile dask-image fpdf fpdf2` <br />
`conda install -n py38 -c conda-forge jupyterlab_widgets`

#### install pyroch
`pip3 install torch torchvision torchaudio` <br />

#### install pip packages
`pip install --no-deps fabio`  <br />
`pip install py4xs` <br />
`pip install matplotlib jupyterlab ipympl ipywidgets seaborn mplcursors plotly biopython nglview pystackreg` <br />

######### CAUTION!
#### remove the environment
`conda env remove -n py38`

### jupyter-lab reset config
`jupyter-lab --generate-config`

### jupyter labextension install
`jupyter labextension install @jupyter-widgets/jupyterlab-manager jupyter-matplotlib`

First written on Feb 05, 2021