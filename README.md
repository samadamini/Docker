# Converting Your Conda Environment to an Apptainer Container

This tutorial shows you how to convert a conda environment into a portable Apptainer container image. This way anyone can reproduce your conda environment on a Linux machine. 

## Prerequisites
### Conda pack 
- To pack your environment you need `conda-pack` (already installed on the HPC)
- The conda-pack tool creates relocatable archives of conda environments, solving the critical problem that conda environments break when moved due to hard-coded paths. 
- After using `conda-pack` to collect the environmen, `conda-unpack` is critical to fix internal paths. Without this unpacking step, Python will fail to find packages because import paths remain incorrect.
### Apptainer
- Already installed on the HPC

## Step 1: Pack Your Conda Environment

Pack your conda environment into a tarball:

```bash
conda activate myenv
conda-pack -n myenv -o myenv.tar.gz
```

## Step 2: Write the Apptainer Definition File

Create a definition file (e.g., `myenv.def`):

```apptainer
Bootstrap: docker
From: ubuntu:22.04

%files
    ./myenv.tar.gz /opt/myenv.tar.gz

%post
    # Extract conda environment
    mkdir -p /opt/conda
    tar --no-same-owner -xzf /opt/myenv.tar.gz -C /opt/conda
    /opt/conda/bin/python /opt/conda/bin/conda-unpack
    
    # Clean up
    rm -f /opt/myenv.tar.gz
    
    # Create mount points
    mkdir -p /opt/data /opt/code

%environment
    export PATH=/opt/conda/bin:$PATH
    export PYTHONPATH=/opt/code:$PYTHONPATH

%runscript
    exec /opt/conda/bin/python "$@"

%help
    Container with conda-packed environment.
    
    Mount points:
      /opt/data  - Your data directory
      /opt/code  - Your Python code
```

## Step 3: Build the Container Image

Build the Apptainer image:

```bash
apptainer build --ignore-fakeroot-command myenv.sif myenv.def
```
`myenv.sif` is the image of your environment and can be used via apptainer commands.
## Run Your Code

### How to use the `.sif` image using apptainer.

```bash
apptainer run myenv.sif script.py
apptainer exec myenv.sif python script.py
```



### Bind your code and data directories:

```bash
apptainer exec \
    --bind /path/to/code:/opt/code \
    --bind /path/to/data:/opt/data \
    myenv.sif python /opt/code/script.py
```

## Complete Example

Here's a full workflow:

```bash
# 1. Pack your environment
conda activate myproject
conda-pack -n myproject -o myproject.tar.gz

# 2. Create myproject.def (see template above)

# 3. Build the container
apptainer build --ignore-fakeroot-command myproject.sif myproject.def

# 4. Run your code
apptainer exec \
    --bind $(pwd):/opt/code \
    --bind /data:/opt/data \
    myproject.sif python /opt/code/train.py

# 5. With GPU
apptainer exec --nv \
    --bind $(pwd):/opt/code \
    --bind /data:/opt/data \
    myproject.sif python /opt/code/train.py
```


Your conda environment is now containerized and ready for HPC systems!