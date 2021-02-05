# install nodejs
https://nodejs.org/en/

# install Xcode
xcode-select --install

#  install miniforge3 and install Link - https://github.com/conda-forge/miniforge
cd ~/Downloads
sh /Users/bashit.a/Downloads/Miniforge3-MacOSX-arm64.sh 

# install homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
nano ~/.zshrc
export PATH=$PATH:/opt/homebrew/bin
source ~/.zshrc
brew install wget cmake

# creat py38 environment
conda create -n py38 python=3.8.6 -y && conda activate py38

# install packages check (node >=14, npm>=6, gcc>= clang version 12.0.0)
node -v
npm -v 
gcc -v

# install pip packages
pip3 install --no-deps fabio

# install conda packages
conda install -y -c conda-forge scipy h5py pandas matplotlib opencv scikit-learn seaborn jupyterlab ipympl 

# py4xs installation (download folder to the folder where your h5 load files)
https://github.com/NSLS-II-LIX/py4xs