https://www.waveshare.com/wiki/DonkeyCar_for_Pi-Setup_Linux_PC

***


sudo apt  install awscli -y

sudo apt install zip unzip -y

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash ./Miniconda3-latest-Linux-x86_64.sh

**Close and open terminal**

mkdir projects

cd projects

git clone https://github.com/autorope/donkeycar

cd donkeycar

git checkout main

conda install mamba -n base -c conda-forge

mamba env create -f install/envs/ubuntu.yml

conda activate donkey

pip install -e .[pc]

aws configure

cd /home/ubuntu/mycar