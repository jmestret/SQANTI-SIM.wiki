# :warning: UNDER CONSTRUCTION :construction:

## Tutorial: transcriptome reconstruction pipeline performance evaluation with SQANTISIM

This tutorial goes through the SQANTISIM pipeline **from end to end** covering the following topics:

- [Classify reference transcripts](#classif)
- [Design experiment for simulation](#design)
- [Simulate reads](#sim)
- [Run your transcriptome reconstruction pipeline](#recons)
- [Evaluate identification and discovery performance](#eval)

In this tutorial, we will evaluate the performance of a transcript identification pipeline using the SQANTISIM pipeline. We will first classify all transcripts from the reference annotation in its potential SQANTI3 structural category starting from an example dataset. Secondly, we will decide how many novel and known transcripts we want to simulate, and we will simulate them. Then we will run a transcript identification pipeline with our new modified reference annotation and the simulated reads. Finally, we will evaluate its performance and generate the SQANTISIM report.

First we will generate our working directory and activate the SQANTISIM conda environment. Please refer to [Requirements and installation](https://github.com/jorgemt98/SQANTISIM/wiki/Requirements-and-installation) in case you don't have SQANTISIM installed yet.

```
mkdir sqantisim_tutorial
cd sqantisim_tutorial
source activate SQANTISIM.env
```

After activating the Anaconda environment your prompt should look similar to this:

```
(SQANTISIM.env)$
```

The environment has to be always active when using the SQANTISIM scripts. To finish with the set up, we will add `cDNA_Cupcake/sequence` to `$PYTHONPATH`.

```
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/
```

### <a name="classif"></a>Step 1. Classify reference transcripts

In order to simulate transcripts based on the SQANTI3 structural categories definitions, we need to classify all the transcripts from the reference in its potential structural category, assuming that the **query transcript cannot match with itself**. We will use the *classif* mode of SQANTISIM, which implements an adapted version of the SQANTI3 structural category classification algorithm.

Please note that the reference annotation must be supplied in GTF format. An example of reference transcriptome and its required format is [GENCODE](https://www.gencodegenes.org/). In this tutorial we will be using a subset of the *Homo sapiens* [Ensembl genome assembly and gene annotation](http://www.ensembl.org/Homo_sapiens/Info/Index). We start by downloading the example dataset of the human chromosome 12 (reference genome size: 130 MB, reference annotation size: 75 MB, PacBio full-length reads size: 429 MB).

```
wget
tar -xvzf
```

In order to classify the reference transcripts in the SQANTI3 structural categories we will run SQANTISIM in *classif* mode.

```
python sqantisim.py classif \
    --gtf Homo_sapiens.GRCh38.chr12.gtf
```

This will generate and index file called **sqantisim_index.tsv** with all the transcripts of the reference annotation classified in its potential structural category. In the terminal a summary table with the number of transcripts classified in each structural category will be printed.

```
_______________________________________________________________________________
S Q A N T I - S I M 📊

Classification summary Table 🔎
_______________________________________________________________________________
| full-splice_match: 320
| incomplete-splice_match: 2548
| novel_in_catalog: 4262
| novel_not_in_catalog: 4503
| fusion: 120
| antisense: 404
| genic_intron: 3
| genic: 86
| intergenic: 1285
```

### <a name="design"></a>Step 2. Design experiment for simulation

### <a name="sim"></a>Step 3. Simulate reads

### <a name="recons"></a>Step 4. Run a transcriptome reconstruction pipeline

### <a name="eval"></a>Step 5. Evaluate identification and discovery performance
