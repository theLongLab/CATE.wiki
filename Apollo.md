
![wiki Apollo Hello](https://github.com/user-attachments/assets/01e02a28-a951-4f1c-a80a-7e9e595ce143)

## Introduction

Apollo is a comprehensive simulation software for epidemics in a population complete with within-host dynamics. It is powered by CATE, our large-scale parallel processing architecture.

Apollo is a stochastic evolutionary simulator for _haploid_ viruses, designed to study the progression of a disease across a population. Apollo’s simulations move _forward in time_ and aim to facilitate the design of highly dynamic and robust simulation models for studying within-host viral evolution and disease spread.

To achieve this level of granularity in epidemic capture Apollo is based on **five epidemiological hierarchies**.

1. Network/ Population 
1. Host 
1. Within-host Tissue 
1. Within-host Genome 
1. Viral genome 

![Figure_1_ver_2](https://github.com/user-attachments/assets/58906740-b71b-45a4-b2a3-8fd22d8b7330)

As shown above, Apollo begins at the population level with the generation of contact networks that govern the transmission of the disease across the population. Next, it factors the host model, with the flexibility to implement heterogeneity in host types, accounting from tissue to cellular level dynamics with features to implement host behavioral patterns. Finally, Apollo accounts for evolutionary mechanics ranging from mutations, proofreading, recombination, and the subsequent phenotypic expressions that result in selection pressures.

***

## Software Overview

Apollo is provided as part of the CATE software framework. In addition to the main simulator function, it comes equipped with its own five utility tools intended to assist with the downstream analysis of the resultant simulations.

_Now, when you install CATE, you get Apollo along with it._

A key **improvement** of Apollo over CATE is that it can use multiple NVIDIA CUDA GPUs.

### Parameter files

Apollo requires four different types of parameter files to function, allowing the user to configure the simulation across the five different hierarchies. Consistent with CATE, these too are JSON files. They are as follows:

1. Master parameter file
2. Network parameter file
3. Host parameter file
4. Sequence parameter file

Apollo's user manual provides a detailed description of the setup and configuration of the Parameter files. A sample set of the parameter files is also available in [CATE's GitHub repository](https://github.com/theLongLab/CATE/tree/main/default_Parameter_Files_Apollo).

### Function execution

Apollo in CATE has the main simulator tool and five utility tools. The following text provides only an overview of function execution. For a detailed understanding, please read the user manual.

#### Apollo simulator

This is the main simulator tool named Apollo now fully integrated into CATE. Users can pass the instruction to execute the simulator by using either `--simulator` or `-sim`. The main Master parameter file has to be passed into CATE along with the function.

Function execution:
To execute the Apollo simulator function we pass the argument below followed by the location of the master_parameters.json file.

`./CATE -sim master_parameters.json` or `./CATE --simulator master_parameters.json`

#### Utility functions

As stated, Apollo comes equipped with five utility functions. Let's look at what they are and how they can be executed.

##### Haplotype retriever

Retrieves unique sequence configurations complete with the tissue, generation, sequence configuration, and frequency. The haplotype retriever also provides information on virion sequences that became parents, progeny that survived till the end of the generation, and all sequences.

Function execution:
To execute the Apollo haplotype retriever function, we pass the argument below, followed by the location of the master_parameters.json file.

`./CATE -hr master_parameters.json` or `./CATE --hapretrieve master_parameters.json`

##### Pedigree retriever

The pedigree retriever maps the parental relationships of a given sequence within a given host’s tissue from a given generation. It provides the pedigree of all sequences found in the given generation of the host’s tissues. The pedigree is traced for each sequence till the initial ancestral genomes are identified.

Function execution:
To execute the Apollo pedigree retriever function, we pass the argument below, followed by the location of the master_parameters.json file.

`./CATE -pedr master_parameters.json` or `./CATE --pedretrieve master_parameters.json`

##### Segregating sites matcher

In an individual, a given set of query sequences is matched by alignment to simulated sequences by the given degree of matching segregating sites. For each matched sequence, a summary of the matched sequence, complete with the percentage matched, mismatched bases, if any, and their occurrences in generation and tissue, is provided.

Function execution:
To execute the Apollo segregating sites matcher function, we pass the argument below,w followed by the location of the master_parameters.json file.

`./CATE -segm master_parameters.json` or `./CATE --segmatch master_parameters.json`

##### Base substitution model to JSON

Converts the base substitution *.csv to Apollo’s JSON format.

Function execution:
To execute the Apollo base substitution model to JSON function, we pass the argument below, followed by the location of the master_parameters.json file.

`./CATE -s2j master_parameters.json` or `./CATE --site2json master_parameters.json`

##### Recombination hotspots to JSON

Converts the recombination hotspots *.csv to Apollo’s JSON format.

Function execution:
To execute the Apollo recombination hotspots to JSON function we pass the argument below, followed by the location of the master_parameters.json file.

`./CATE -r2j master_parameters.json` or `./CATE --recom2json master_parameters.json`

***

## How to use

A detailed user manual describing how to use CATE is provided below:

[Apollo's user manual](https://github.com/theLongLab/CATE/blob/main/Apollo_User_Manual/Apollo_User_Manual.pdf)

Apollo also comes with a video tutorial, you can either download and watch using the GitHub repo's version or watch online via Vimeo:. The links to both are below:

[GitHub repo tutorial](https://github.com/theLongLab/CATE/blob/main/Apollo_User_Manual/Apollo_video_tutorial.mp4)

[Vimeo link](https://vimeo.com/1079571253/571b3b6fd3)

***
## About

![Apollo-banner](https://github.com/user-attachments/assets/b6e14e02-021b-4ec8-b83f-ba1c51e102c7)

Apollo represents a revolution in epidemic modeling, offering researchers a versatile and powerful tool to explore, analyze, and anticipate various epidemic scenarios with unprecedented speed and accuracy at individual virion resolution.