**In this section we will look at how to install CATE**

CATE can be used on device or online using Google Colab.

### CATE on Google Colab

To use CATE online via Google Colab please use the link: [CATE on Colab](https://colab.research.google.com/drive/1p8I2umE1U2gEB95eKwg0-fdtOLbgR13-?usp=sharing).

__Please note to use a Colab session with a CUDA-enabled GPU (E.g. T4 GPU).__

### Installing CATE via Anaconda

[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/version.svg)](https://anaconda.org/deshan_cate/cate)
[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/latest_release_date.svg)](https://anaconda.org/deshan_cate/cate)
[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/platforms.svg)](https://anaconda.org/deshan_cate/cate)

CATE is available on [Anaconda](https://anaconda.org/deshan_CATE/cate). If you are on an HPC running SLURM make sure to load the following modules before installing CATE via Anaconda.

Load the GCC compiler or higher:\
`module load gcc/10.2.0`

Load the NVCC compiler or higher:\
`module load cuda/11.3.0`

In certain instances, the GCC module will not be required to be loaded and only loading the CUDA module is sufficient. The Anaconda installer is designed to install the CUDA Toolkit if required.

`conda install deshan_cate::cate`


### On device installation

To install CATE as is you will have to download the code from our [GitHub repository](https://github.com/theLongLab/CATE) and compile it on-site.

The recommended command line prompts are provided below.

### Download the repository

Download the repository using the following command:\
`git clone "https://github.com/theLongLab/CATE/"`

Navigate into the downloaded folder:\
`cd CATE/`

### Load the modules

_In some instances you will have to have both the GCC and NVCC compilers loaded,_
\
_usually having the nvcc compiler loaded is sufficient._

Load the GCC compiler:\
`module load gcc/10.2.0`

Load the NVCC compiler:\
`module load cuda/11.3.0`

### Compile the code

Compile the code using:\
`nvcc -std=c++17 *.cu *.cpp -o "CATE"`

### Test run

Try running the executable by typing the following (this will print the help menu):\
`./CATE -h`
