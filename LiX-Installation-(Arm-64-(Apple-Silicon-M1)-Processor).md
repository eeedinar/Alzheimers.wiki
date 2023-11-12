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

#### create py3.11 environment
`conda create -n py311 python=3.11 -y && conda activate py311`

#### install packages check 
(node >=18, npm>=9.5, gcc>= clang version 12.0.0 conda 23.5.0 pip 23.1.2) <br />
`node -v` <br />
`npm -v ` <br />
`gcc -v` <br />
`conda --version` <br />
`pip --version` <br />


#### install conda packages
`conda install -y -c conda-forge h5py hdf5plugin hdf5-external-filter-plugins-lz4 pandas opencv scikit-learn seaborn pypdf2 tifffile dask-image fpdf fpdf2 fabio py4xs matplotlib jupyterlab ipympl ipywidgets seaborn mplcursors plotly biopython nglview pystackreg jupyterlab_widgets`

#### install pip packages 
`pip install openpyxl`


#### Scipy with HDBSCAN
`conda remove scikit-learn` <br />
`pip install --pre --extra-index https://pypi.anaconda.org/scientific-python-nightly-wheels/simple scikit-learn`

#### install pyroch
`pip3 install torch torchvision torchaudio`

######### CAUTION!
#### remove the environment - if any errors
`conda env remove -n py311`

### jupyter-lab reset config - if any errors
`jupyter-lab --generate-config`

### jupyter labextension install - if any errors
`jupyter labextension install @jupyter-widgets/jupyterlab-manager jupyter-matplotlib`

First written on Feb 05, 2021