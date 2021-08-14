1. logon to your discovery cluster
2. check what python version is present in your computer, which should be greater than 3.8 (check by using tab after writing anaconda)
`module load anaconda3`
3. run the cell to confirm the verion
`python3`
3. create environment
`conda create -n py38 python=3.8.8 -y && conda activate py38`
4. install packages
`conda install -y -c conda-forge scipy h5py pandas matplotlib opencv scikit-learn seaborn jupyterlab ipympl pypdf2 mplcursors fabio psutil`
