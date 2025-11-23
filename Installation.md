**In this section we will look at how to install CATE**

![C/C++ CUDA CI](https://github.com/theLongLab/CATE/actions/workflows/c-cpp.yml/badge.svg)

CATE can be used on-device (installation time usually less than 5 minutes) or online using Google Colab or NVIDIA Launchables.

## CATE on Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theLongLab/CATE/blob/main/Colab_CATE/CATE_on_Colab.ipynb)

To use CATE online via Google Colab please use the link: [CATE on Colab](https://colab.research.google.com/drive/1p8I2umE1U2gEB95eKwg0-fdtOLbgR13-?usp=sharing).

__Please note to use a Colab session with a CUDA-enabled GPU (E.g. T4 GPU).__

## CATE on NVIDIA Launchables

To use CATE online via NVIDIA Launchables please use the link: [CATE on NVIDIA Launchables](https://brev.nvidia.com/launchable/deploy?launchableID=env-35fDI20oNdPrIRZQyZXwF5IkDIz), or click the badge below:

[![ Click here to deploy.](https://brev-assets.s3.us-west-1.amazonaws.com/nv-lb-dark.svg)](https://brev.nvidia.com/launchable/deploy?launchableID=env-35fDI20oNdPrIRZQyZXwF5IkDIz)

## On device installation via Anaconda

[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/version.svg)](https://anaconda.org/deshan_cate/cate)
[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/latest_release_date.svg)](https://anaconda.org/deshan_cate/cate)
[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/platforms.svg)](https://anaconda.org/deshan_cate/cate)
[![Anaconda-Server Badge](https://anaconda.org/deshan_cate/cate/badges/downloads.svg)](https://anaconda.org/deshan_cate/cate)

To install CATE using the [Anaconda package](https://anaconda.org/deshan_CATE/cate) execute the following command.

`conda install deshan_cate::cate`

**To note:** The conda install, by default, will not install the latest gcc compiler for system stability reasons. _If you get a libgcc error_, please use the command below to install conda's libgcc and run the above CATE install.

`conda install -c conda-forge libgcc`

### Test run

Try running the executable by typing the following (this will print the help menu):\
`CATE -h`

## On device installation via GitHub

To install CATE as is you will have to download the code from our [GitHub repository](https://github.com/theLongLab/CATE) and compile it on-site.

The recommended command line prompts are provided below.

### Download the repository

Download the repository using the following command:\
`git clone "https://github.com/theLongLab/CATE/"`

Navigate into the downloaded folder:\
`cd CATE/`

### Load the modules

_In some instances you will have to have both the GCC and NVCC compilers loaded,_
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
