# Prerequisties, usage and concepts

_SNS consists of multiple routes (or workflows). Each route contains multiple segments (or steps)._

The sample sheets and most output are in a CSV format for macOS Quick Look (spacebar file preview) compatibility.

##  Pre-requisites: 

###  Download Github code:

Download the code in an empty project directory.

    git clone --depth 1 https://github.com/Naiklab/sns-ext

### Install Miniconda3:

Installation Instructions: https://docs.anaconda.com/miniconda/install/

For Minerva, please use Linux terminal installation instructions and ensure no other conda software is currently activated.


## Activate base sns-ext environment 

    conda activate /sc/arion/projects/naiklab/ikjot/conda_envs/sns-ext-base-environment    

***Please ensure miniconda3 is installed and activated before running the source activate command specified above-**


## Specify the reference genome.

    sns-ext/generate-settings <genome>   

`genome`- Choose between hg38 (human) or mm10 (mouse)

## Generate a sample sheet based on a directory of FASTQ files.

    sns-ext/gather-fastqs <fastq_dir>    

## Deactivate base sns-ext environment 

    conda deactivate    

## Run the analysis using a specific route.

    sns-ext/run <route>   

`route` - currently operational routes include the following :- 
* [rna-star](https://igordot.github.io/sns/routes/rna-star)
* [rna-star-groups-dge](https://igordot.github.io/sns/routes/rna-star-groups-dge.html) 
* [atac](https://igordot.github.io/sns/routes/atac.html)
