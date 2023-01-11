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

#### creat py38 environment
`conda create -n py38 python=3.8 -y && conda activate py38`

#### install packages check 
(node >=14, npm>=6, gcc>= clang version 12.0.0) <br />
`node -v` <br />
`npm -v ` <br />
`gcc -v` <br />

#### install conda packages
`conda install -y -c conda-forge scipy h5py pandas matplotlib opencv scikit-learn seaborn pypdf2 mplcursors tifffile dask-image fpdf fpdf2`

#### install pip packages
`pip3 install --no-deps fabio`  <br />
`pip3 install py4xs hdf5plugin ipywidgets jupyterlab ipympl plotly biopython nglview pystackreg` <br />

#### install pyroch
`pip install --pre torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/nightly/cpu`

######### CAUTION!
#### remove the environment
`conda env remove -n py38`

First written on Feb 05, 2021