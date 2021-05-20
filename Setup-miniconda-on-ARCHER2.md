# Notes setting up PyNEMO on ARCHER2

Install miniconda
```
cd /work/n01/n01/<user>
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod u+x Miniconda3-latest-Linux-x86_64.sh 
./Miniconda3-latest-Linux-x86_64.sh
```
Install in `/work/n01/n01/$USER/miniconda3` when prompted.

Allow it to modify ``PYTHONPATH`` in ``.bashrc``
Close and open shell

----

Install PyNEMO
```
cd /work/n01/n01/$USER
git clone https://github.com/NOC-MSM/PyNEMO.git

cd PyNEMO
git checkout IMMERSE
conda env create -f pynemo_37.yml
conda activate pynemo3

 # Build and install pynemo
#export JAVA_HOME=/usr/lib64/jvm/java  # Already set

python setup.py build
export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3/lib/python3.7/site-packages:$PYTHONPATH
python setup.py install

```

Verify it works:
``pynemo -h``



----


----

Install PyNEMO (master branch)
```
cd /work/n01/n01/$USER
git clone https://github.com/NOC-MSM/PyNEMO.git

cd PyNEMO
git checkout master
conda env create -f pynemo_37.yml
conda activate pynemo3_master

 # Build and install pynemo
#export JAVA_HOME=/usr/lib64/jvm/java  # Already set

python setup.py build
export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3_master/lib/python3.7/site-packages:$PYTHONPATH
python setup.py install

```

Verify it works:
``pynemo -h``