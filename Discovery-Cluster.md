1. logon to your discovery cluster
2. check what python version is present in your computer, which should be greater than 3.8 (check by using tab after writing anaconda)
`module load anaconda3`
3. run the cell to confirm the verion
`python3`
3. create environment
`conda create -n py38 python=3.8.8 -y && conda activate py38`
4. install packages
`conda install -y h5py hdf5plugin hdf5-external-filter-plugins-lz4 pandas scikit-learn seaborn pypdf2 tifffile dask-image fpdf fpdf2 fabio py4xs matplotlib jupyterlab ipympl ipywidgets seaborn mplcursors plotly biopython nglview pystackreg jupyterlab_widgets`
5. Again, install packages
`conda install -y -c conda-forge py4xs fabio mplcursors fpdf2 hdf5-external-filter-plugins-lz4 nglview hdf5plugin plotly`
6. warpt install
 `pip install wrapt`