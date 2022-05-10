<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

Install miniconda
```
cd /work/n01/n01/$USER
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod u+x Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
```
Install in `/work/n01/n01/$USER/miniconda3` when prompted.

Allow it to modify ``PYTHONPATH`` in ``.bashrc``

Close and open shell (do it!)

----

Install PyNEMO (to be skipped - IMMERSE branch is not updated, go to the next section and install the master branch)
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
conda env create -f pynemo_39.yml
conda activate pynemo


python setup.py build
export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo/lib/python3.9/site-packages:$PYTHONPATH
python setup.py install

```

Verify it works:
``pynemo -h``
