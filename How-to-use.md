**In this section, we will look at how to use each of CATE's functions.**

By reading this section the end user will know the following:
1. How to execute each function of CATE.
2. How to prepare the prerequisites that specific functions might need. 
3. What are CATE's CLI prompts and what do they mean?
4. Understanding errors and how to solve them.

Before we dive into the functions we will start off by making ourselves familiar with CATE's prompts and other end-user information.

***
## Understanding CLI messages

CATE is designed to be executed through the command line and will run without any further input from the user. However, CATE will continue to provide the user with a series of messages updating the user on its progress and execution.

First, we will look at the simplest form of such a message, through the image below.

![fig1](https://user-images.githubusercontent.com/55466094/203870472-e570c0e7-78cd-45a5-9892-343bacc63b00.png)

As shown CATE's typical output can be divided into 5 sections. Let us look at sections 2, 3, 4, and 5 in a bit more detail to get a better understanding of what these messages mean.

**Section 2**

![fig2](https://user-images.githubusercontent.com/55466094/203878895-943149e7-2c76-469b-ba2a-ed4b9e7d3a5d.png)

Section 2 describes the location of the output and intermediate folders. These are specified via the parameters file which we will look at later in the parameter file sections.

In the given example these folders already exist, if they do not CATE will automatically create them in the user-specified location. This will then be indicated by a folder-created message.

In certain instances, CATE does not require an intermediate file. In such instances, its information will not be displayed.

**Section 3**

![fig 3](https://user-images.githubusercontent.com/55466094/203879789-3f851169-bf11-4cbb-84a8-d49f7babedf3.png)

Following section 2, Section 3 will indicate the details of the selected function. All function's using a CUDA GPU will have their names preceded by the statement _CUDA powered_.