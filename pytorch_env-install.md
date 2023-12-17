1. `ssh -Y bashit.a@login.discovery.neu.edu`
2. `conda create --name pytorch_env python=3.8 -y`
3. `source activate pytorch_env`
4. `module load cuda/11.7`
5. `conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia -y`


6. `srun --partition=gpu --nodes=1 --pty --gres=gpu:v100-sxm2:1 --ntasks=1 --mem=4GB --time=01:00:00 /bin/bash`
7. `source activate pytorch_env`
8. `python -c 'import torch; print(torch.cuda.is_available())'`


9. `conda create -n my_env --clone pytorch_env`
10. `source activate my_env`
11. `module load cuda/11.7`
11. `conda install -y -c conda-forge scipy h5py pandas opencv scikit-learn seaborn pypdf2 tifffile dask-image fpdf fpdf2 tqdm`
12. `pip install --no-deps fabio`
13. `pip install h5py py4xs hdf5plugin openpyxl`
14. `conda install -c anaconda scikit-learn`

