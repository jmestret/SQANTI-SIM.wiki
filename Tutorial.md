# :warning: UNDER CONSTRUCTION :construction:

## Tutorial: transcriptome reconstruction pipeline performance evaluation with SQANTISIM

This tutorial goes through the SQANTISIM pipeline **from end to end** covering the following topics:

- [Classify reference transcripts](#classif)
- [Design experiment for simulation](#design)
- [Simulate reads](#sim)
- [Run your transcriptome reconstruction pipeline](#recons)
- [Evaluate identification and discovery performance](#eval)

In this tutorial, we will evaluate the performance of a transcript identification pipeline using the SQANTISIM pipeline. We will first classify all transcripts from the reference annotation in its potential SQANTI3 structural category starting from an example dataset. Secondly, we will decide how many novel and known transcripts we want to simulate, and we will simulate them. Then we will run a transcript identification pipeline with our new modified reference annotation and the simulated reads. Finally, we will evaluate its performance and generate the SQANTISIM report.

### <a name="classif"></a>Step 1. Classify reference transcripts

In order to simulate transcripts based on the SQANTI3 structural categories definitions, we need to classify all the transcripts from the reference in its potential structural category, assuming that the **query transcript cannot match with itself**. We will use the *classif* mode of SQANTISIM, which implements an adapted version of the SQANTI3 structural category classification algorithm.

Please note that the reference annotation must be supplied in GTF format. An example of reference transcriptome and its required format is [GENCODE](https://www.gencodegenes.org/). In this tutorial we will be using a subset of the *Homo sapiens* [Ensembl genome assembly and gene annotation](http://www.ensembl.org/Homo_sapiens/Info/Index). We start by generating a working directory and downloading the example dataset of the human chromosome 12 (reference genome size: 130 MB, reference annotation size: 75 MB, PacBio full-length reads size: 429 MB).

```
mkdir sqantisim_tutorial
cd sqantisim_tutorial

wget
tar -xvzf
```

Please refer to [Requirements and installation](https://github.com/jorgemt98/SQANTISIM/wiki/Requirements-and-installation) in case you don't have SQANTISIM installed yet.

In order to classify the reference transcripts in the SQANTI3 structural categories we will run SQANTISIM in *classif* mode. We will need to activate our Anaconda environment and add `cDNA_Cupcake/sequence` to `$PYTHONPATH`. Make sure you always work with the `(SQANTISIM.env)$` activated.

```
source activate SQANTISIM.env
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/

python sqantisim.py classif \


```






### <a name="design"></a>Step 2. Design experiment for simulation

### <a name="sim"></a>Step 3. Simulate reads

### <a name="recons"></a>Step 4. Run a transcriptome reconstruction pipeline

### <a name="eval"></a>Step 5. Evaluate identification and discovery performance
