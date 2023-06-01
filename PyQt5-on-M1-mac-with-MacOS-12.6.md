#### create pyqt environment
conda create --name venv python=3.11 -y && conda activate venv

conda install pyqt


#### install conda packages
`conda install -y -c conda-forge scipy h5py hdf5plugin hdf5-external-filter-plugins-lz4 pandas opencv scikit-learn seaborn pypdf2 tifffile dask-image fpdf fpdf2 matplotlib jupyterlab ipympl ipywidgets seaborn mplcursors plotly biopython nglview pystackreg py4xs`


#### pytorch on MacOS 12.3+
`conda install pytorch::pytorch torchvision torchaudio -c pytorch`
