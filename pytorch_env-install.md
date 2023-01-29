1. `ssh -Y bashit.a@login.discovery.neu.edu`
2. `conda create --name pytorch_env python=3.9 -y`
3. `source activate pytorch_env`
4. `module load cuda/11.7`
5. `conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia -y`


6. `srun --partition=gpu --nodes=1 --pty --gres=gpu:v100-sxm2:1 --ntasks=1 --mem=4GB --time=01:00:00 /bin/bash`
7. `source activate pytorch_env`
8. `python -c 'import torch; print(torch.cuda.is_available())'`

9. `conda create -n my_env --clone pytorch_env`


