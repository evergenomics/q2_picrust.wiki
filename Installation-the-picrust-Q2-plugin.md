These instructions will assume you have a conda environment named qiime2 installed. 

1. Activate this environment:

`source activate qiime2`

2. Download and install PICRUSt2:

```
wget https://github.com/picrust/picrust2/releases/download/v2.0.3-b/picrust2-2.0.3-b.zip;
unzip picrust2-2.0.3-b.zip;
cd picrust2-2.0.3-b;
conda-env update -n qiime2 -f picrust2-env.yaml;
pip install --editable .
```
3. Test the installation:

`pytest tests/test_hsp.py tests/test_metagenome_pipeline.py tests/test_run_minpath.py tests/test_util.py`

4. Download the q2-picrust2 plugin GitHub Repo and install:

```
cd ..
wget https://github.com/gavinmdouglas/q2-picrust2/releases/download/v0.0.2/q2-picrust2-0.0.2.zip
unzip q2-picrust2-0.0.2.zip
cd q2-picrust2-0.0.2
python setup.py install
qiime dev refresh-cache
cd ..
```