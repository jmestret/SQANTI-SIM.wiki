## Tutorial: Evaluation of the performance of a long-read transcriptome reconstruction pipeline using SQANTI-SIM 

This tutorial goes through the SQANTI-SIM pipeline **from end to end** covering the following topics:

- [Classify reference transcripts](#classif)
- [Design experiment for simulation](#design)
- [Simulate reads](#sim)
- [Run your transcriptome reconstruction pipeline](#recons)
- [Evaluate identification and discovery performance](#eval)

In this tutorial, we will evaluate the performance of a transcript identification pipeline using the SQANTI-SIM pipeline. We will first classify all transcripts from the reference annotation in its potential SQANTI3 structural category starting from an example dataset. Secondly, we will decide how many novel and known transcripts we want to simulate, and we will simulate them. Then we will run a transcript identification pipeline with our new modified reference annotation and the simulated reads. Finally, we will evaluate its performance and generate the SQANTI-SIM report.

First we will generate our working directory and activate the SQANTI-SIM conda environment. Please refer to [Requirements and installation](https://github.com/jorgemt98/SQANTI-SIM/wiki/Requirements-and-installation) in case you don't have SQANTI-SIM installed yet.

```
mkdir sqanti-sim_tutorial
cd sqanti-sim_tutorial
conda activate SQANTI-SIM.env
```

After activating the Anaconda environment your prompt should look similar to this:

```
(SQANTI-SIM.env)$
```

The environment has to be always active when using the SQANTI-SIM scripts. To finish with the set up, we will add `cDNA_Cupcake/sequence` and `SQANTI-SIM` to `$PYTHONPATH`.

```
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/
export PATH="$PATH:<path_to>/SQANTI-SIM/"
```

### <a name="classif"></a>Step 1. Classify reference transcripts

In order to simulate transcripts based on the SQANTI3 structural categories definitions, we need to classify all the transcripts from the reference in its potential structural category, assuming that the **query transcript cannot match with itself**. We will use the *classif* mode of SQANTI-SIM, which implements an adapted version of the SQANTI3 structural category classification algorithm.

Please note that the reference annotation must be supplied in GTF format. An example of reference transcriptome and its required format is [GENCODE](https://www.gencodegenes.org/). In this tutorial we will be using a subset of the *Homo sapiens* [Ensembl genome assembly and gene annotation](http://www.ensembl.org/Homo_sapiens/Info/Index). We start by downloading the example dataset of the human chromosome 12 (reference genome size: 130 MB, reference annotation size: 1.4 GB, PacBio full-length reads size: 429 MB).

```
wget http://ftp.ensembl.org/pub/release-107/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.12.fa.gz
gunzip Homo_sapiens.GRCh38.dna.chromosome.12.fa.gz 

wget http://ftp.ensembl.org/pub/release-107/gtf/homo_sapiens/Homo_sapiens.GRCh38.107.chr.gtf.gz
gunzip Homo_sapiens.GRCh38.107.chr.gtf.gz
grep "^12" Homo_sapiens.GRCh38.107.chr.gtf > Homo_sapiens.chr12.gtf
rm Homo_sapiens.GRCh38.107.chr.gtf
```

In order to classify the reference transcripts in the SQANTI3 structural categories we will run SQANTI-SIM in *classif* mode.

```
sqanti-sim.py classif \
    --gtf Homo_sapiens.chr12.gtf
```

This will generate and index file called **sqanti-sim_index.tsv** with all the transcripts of the reference annotation classified in its potential structural category. In the terminal a summary table with the number of transcripts classified in each structural category will be printed.

```
_______________________________________________________________________________
S Q A N T I S I M 📊

Classification summary Table 🔎
_______________________________________________________________________________
| full-splice_match: 255
| incomplete-splice_match: 2566
| novel_in_catalog: 4385
| novel_not_in_catalog: 4552
| fusion: 121
| antisense: 407
| genic_intron: 3
| genic: 92
| intergenic: 1290
```

### <a name="design"></a>Step 2. Design experiment for simulation

In order to simulate novel reads, we first have to decide how many different transcripts from the different structural categories we want to simulate and with which expression levels. This will generate a **modified reference annotation** without the simulated novel transcripts and will add 3 new columns to the index file: (*sim_type*) indicating if the read is in the reference annotation *known* or if we don't have knowledge about it *novel*, (*requested_counts*) the number of reads to be simulated for that transcript and (*requested_tpm*) with the transcripts per million requested for that transcript.

SQANTI-SIM implements 3 different modes to assign this expression values to the transcripts:

- *equal*: It gives the same expression value to every transcript. Expression levels won't have any variance but you will have a very controlled scenario in which every transcript will be simulated with the same coverage.
- *custom*: With this mode you are able to give different expression values to novel and known transcripts playing with the parameters of two different negative binomial distributions.
- *sample*: With this mode, a real sample is mapped with minimap2 to the transcriptome and a expression distribution is generated from the raw counts. In this mode you are able to simulate the same or different expression between novel and known transcripts, and also to reproduce the isoform complexity profile (number of different expressed isoforms per gene).

We will simulate in *custom* using two NB distributions for the expression levels of known (n = 10, p = 0.5) and novel (n = 5, p = 0.5) transcripts. A total of 1800 known transcripts and 1200 novel transcripts from the three main structural categories of SQANTI3 will be simulated: 400 incomplete splice_match, 400 novel in catalog and 400 novel not in catalog.

```
sqanti-sim.py design custom \
    -i sqanti-sim_index.tsv \
    --gtf Homo_sapiens.chr12.gtf \
    --genome Homo_sapiens.GRCh38.dna.chromosome.12.fa \
    --trans_number 3000 \
    --ISM 400 --NIC 400 --NNC 400 \
    --nbn_known 10 --nbn_novel 5 \
    --seed 1234
```

We will have generated our modified reference annotation (**sqanti-sim_modified.gtf**) and added the new columns to the index file regarding the expression levels.

### <a name="sim"></a>Step 3. Simulate reads

We start by choosing from which sequencing platform we want to simulate our long-reads. We are going to simulate PacBio reads and Illumina reads so our transcript identification pipeline can make use of this data to reconstruct the transcript models. In order not to make the simulation too long, we simulate an small sample of 20000 PacBio reads and 1000000 Illumina reads.

```
sqanti-sim.py sim \
    -i sqanti-sim_index.tsv \
    --gtf Homo_sapiens.chr12.gtf \
    --genome Homo_sapiens.GRCh38.dna.chromosome.12.fa \
    --pb --illumina \
    --long_count 20000 --short_count 1000000 \
    --seed 1234
```

### <a name="recons"></a>Step 4. Run a transcriptome reconstruction pipeline

This step is independent from the SQANTI-SIM pipeline itself. You can run your favorite transcriptome reconstruction pipeline and skip this step. **IMPORTANT**: Remember to provide the modified reference annotation and the simulated reads to your transcriptome reconstruction pipeline.

In order to run our transcriptome reconstruction pipeline, we have to ensure that we are using the simulated reads as input and the **modified reference annotation** as reference. Since the FLAIR pipeline can employ short-read data and a reference annotation to identify transcripts, it will be a good example in this tutorial.

To install FLAIR refer to its [GitHub](https://github.com/BrooksLabUCSC/flair) or run `pip install flair-brookslab`. In this example we will run FLAIR using only long-read data. We will generate the long-read-defined transcriptome with FLAIR in `123` mode using the `--check-splice` option and the other parameters as default.

```
flair 123 \
    -r PacBio_simulated.fasta \
    -g Homo_sapiens.GRCh38.dna.chromosome.12.fa \
    -f sqanti-sim_modified.gtf \
    -o longread_transcriptome \
    --tempdir temp_flair \
    --check_splice
```

### <a name="eval"></a>Step 5. Evaluate identification and discovery performance

Finally, we will generate the report with the evaluation metrics of the performance of the reconstruction algorithm by running SQANTI-SIM in *eval* mode.

```
sqanti-sim.py eval \
    --transcriptome longread_transcriptome.isoforms.gtf \
    --gtf sqanti-sim_modified.gtf \
    --genome Homo_sapiens.GRCh38.dna.chromosome.12.fa \
    -i sqanti-sim_index.tsv \
    -d tutorial_eval \
    --min_support 3
```
