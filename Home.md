## Running on Palmetto

1. Checkout sailfish
```
git clone git@github.com:clemson-cal/sailfish.git
```
2. Install dependency Python modules
```bash
pip3 install --user cffi # only needed for running in CPU mode
pip3 install --user cupy-cuda111 # only needed for running in GPU mode
```
3. Get a compute node
```
qsub -I -l select=1:ncpus=56:mem=200gb:ngpus=2:gpu_model=a100,walltime=24:00:00
```
4. Load the cuda module
```
module load cuda/11.1.1-gcc/9.5.0
```
5. Go to the sailfish directory and run something
```
cd sailfish
./scripts/main.py -g kitp-code-comparison
```
