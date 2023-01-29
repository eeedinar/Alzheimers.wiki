1. `ssh -Y bashit.a@login.discovery.neu.edu`
2. `srun --partition=gpu --nodes=1 --pty --gres=gpu:v100-sxm2:1 --ntasks=1 --mem=4GB --time=01:00:00 /bin/bash`
3. `module load cuda/11.7`
3. `module load anaconda3/2022.05`
4. `conda create --name pytorch_env python=3.9 -y`
5. `source activate pytorch_env`
6. `conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia -y`
7. `python -c 'import torch; print(torch.cuda.is_available())'`