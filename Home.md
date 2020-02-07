### Table of Contents
**[1. OS and software prerequisites](#os-and-software-prerequisites)**<br>
**[2. ChIP-seq processing and analysis](#ChIP-seq-processing-and-analysis)**<br>
**[3. Analysis of EN-TEx ChIP-seq data](#Analysis-of-EN-TEx-ChIP-seq-data)**<br>
**[4. ATAC-seq processing and analysis](#ATAC-seq-processing-and-analysis)**<br>
**[5. Analysis of EN-TEx ATAC-seq data](#Analysis-of-EN-TEx-ATAC-seq-data)**<br>

## 1. OS and software pre-requisites <a name="os-and-software-prerequisites"></a><br>
### 1.1. OS
Make sure your OS fulfills the following requisites:
- Linux (Ubuntu >=Trusty/14.04, __64-bit__)
- Mac (OS X El Capitán >=10.11)
- Windows 7/8/10

### 1.2. Bash/Docker
#### Linux and Mac
The Bash shell is available on Linux and Mac OS. Read the documentation at Docker website to install [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) or [Docker for Mac](https://docs.docker.com/docker-for-mac/install/).
#### Windows
Use [VirtualBox](https://www.virtualbox.org/) or [VMWare player](https://www.vmware.com/es/products/workstation-player.html) to import this [virtual machine](https://public-docs.crg.es/rguigo/Data/dgarrido/ubuntu18withDocker.zip) with `Ubuntu 18.04` and Docker pre-installed. Follow the instructions provided [here](https://public-docs.crg.es/rguigo/Data/dgarrido/instructionsUbuntuVMwithDocker.pdf).

## 2. ChIP-seq processing and analysis<a name="ChIP-seq-processing-and-analysis"></a><br>
The goal of a ChIP-seq experiment is to map the genomic location of a protein of interest (transcription factor, modified histone, RNA polymerase, etc.). In this section we will cover the following topics:
* Workflow of a ChIP-seq experiment
* How to analyze a ChIP-seq experiment
* ENCODE ChIP-seq pipelines

Learn more with our [slides](https://docs.google.com/presentation/d/1R_J-8BTPvpQxLQ2qyidXRgPb-xrLFLiI_fGPQct497Q/edit?usp=sharing) and [hands-on](https://github.com/bborsari/epigenomics_uvic/wiki/2.-ChIP%E2%80%90seq-processing-and-analysis).

## 3. Analysis of EN-TEx ChIP-seq data<a name="Analysis-of-EN-TEx-ChIP-seq-data"></a><br>
The EN-TEx project is the result of a joint effort of the [ENCODE](https://www.encodeproject.org/) and [GTEx](https://gtexportal.org/home/) consortia.  
It's main goal is the expression and regulation analysis of personalized genomes. The project has generated a great resource of [multi-omics datasets](https://www.encodeproject.org/entex-matrix/?type=Experiment&status=released&internal_tags=ENTEx) (RNA-seq, ChIP-seq, ATAC-seq, DNase-seq, HiC, proteomics) across tissues and organs for four genotyped GTEx individuals.   
In this section we will analyze and compare ChIP-seq data of two tissues (stomach and sigmoid colon) of one donor.
Learn more with our [hands-on](https://github.com/bborsari/epigenomics_uvic/wiki/3.-Analysis-of-EN%E2%80%90TEx-ChIP%E2%80%90seq-data).

## 4. ATAC-seq processing and analysis<a name="ATAC-seq-processing-and-analysis"></a><br>


## 5. Analysis of EN-TEx ATAC-seq data<a name="Analysis-of-EN-TEx-ATAC-seq-data"></a><br>


