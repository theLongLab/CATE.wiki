![apollo](https://github.com/user-attachments/assets/6171f586-fd29-48e0-9d88-12b07af46b70)
## Introduction

Apollo is a comprehensive simulation software for epidemics in a population complete with within-host dynamics. It is powered by CATE, our large-scale parallel processing architecture.

Apollo is a stochastic evolutionary simulator for _haploid_ viruses, designed to study the progression of a disease across a population. Apollo’s simulations move _forward in time_ and aim to facilitate the design of highly dynamic and robust simulation models for studying within-host viral evolution and disease spread.

To achieve this level of granularity in epidemic capture Apollo is based on **five main hierarchies** of simulation.

1. Network/ Population 
1. Host 
1. Within-host Tissue 
1. Within-host Genome 
1. Viral genome 

![Figure_1_ver_2](https://github.com/user-attachments/assets/58906740-b71b-45a4-b2a3-8fd22d8b7330)

As shown above, Apollo begins at the population level with the generation of contact networks that govern the transmission of the disease across the population. Next, it factors the host model, with the flexibility to implement heterogeneity in host types, accounting from tissue to cellular level dynamics with features to implement host behavioral patterns. Finally, Apollo accounts for evolutionary mechanics ranging from mutations, proofreading, recombination, and the subsequent phenotypic expressions that result in selection pressures.