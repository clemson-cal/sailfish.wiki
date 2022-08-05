## Running on Palmetto

1. Checkout sailfish
```
git clone git@github.com:clemson-cal/sailfish.git
```
2. Install dependency Python modules
```
pip3 install --user cffi
pip3 install --user cupy-cuda11x
```
3. Get a compute node
```
qsub -I -l select=1:ncpus=56:mem=200gb:ngpus=2:gpu_model=a100,walltime=24:00:00
```
4. Load the cuda module
```
module load cuda/11.6.2-gcc/9.5.0
```
5. Go to the sailfish directory and run something
```
cd sailfish
./scripts/main.py -g kitp-code-comparison
```
