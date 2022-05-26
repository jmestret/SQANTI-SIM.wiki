# :construction: UNDER CONSTRUCTION :construction:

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

The environment has to be always active when using the SQANTISIM scripts. To finish with the set up, we will add `cDNA_Cupcake/sequence` and `SQANTISIM` to `$PYTHONPATH`.

```
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/
export PYTHONPATH=$PYTHONPATH:<path_to>/SQANTISIM/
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
S Q A N T I S I M 📊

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

In order to simulate novel reads, we first have to decide how many different transcripts from the different structural categories we want to simulate and with which expression levels. This will generate a **modified reference annotation** without the simulated novel transcripts and will add 3 new columns to the index file: (*sim_type*) indicating if the read is in the reference annotation *known* or if we don't have knowledge about it *novel*, (*requested_counts*) the number of reads to be simulated for that transcript and (*requested_tpm*) with the transcripts per million requested for that transcript.

SQANTISIM implements 3 different modes to assign this expression values to the transcripts:

- *equal*: It gives the same expression value to every transcript. Expression levels won't have any variance but you will have a very controlled scenario in which every transcript will be simulated with the same coverage.
- *custom*: With this mode you are able to give different expression values to novel and known transcripts playing with the parameters of two different negative binomial distributions.
- *sample*: With this mode, a real sample is mapped with minimap2 to the transcriptome and a expression distribution is generated from the raw counts. In this mode you are able to simulate the same or different expression between novel and known transcripts, and also to reproduce the isoform complexity profile (number of different expressed isoforms per gene).

We will simulate in *sample* mode using a subset of a sample of long read RNA-seq of *Homo sapiens* WTC11 sequenced by Pacific Biosciences Sequel II. This sample was taken from the datasets published at the ENCODE by the LRGASP. We will simulate 1500 known transcripts and 1500 novel transcripts from the three main structural categories of SQANTI3: 500 incomplete splice_match, 500 novel in catalog and 500 novel not in catalog. We will also simulate the isoform complexity distribution and different expression values for novel and known transcripts.

```
python sqantisim.py design sample \
    -i sqantisim_index.tsv \
    --gtf Homo_sapiens.GRCh38.chr12.gtf \
    --genome Homo_sapiens.GRCh38.dna.primary_assembly.chr12.fa \
    --pb_reads IsoSeq3_example_reads.fastq \
    --trans_number 3000 \
    --ISM 500 --NIC 500 --NNC 500 \
    --iso_complex \
    --diff_exp \
    --seed 1234
```

We will have generated our modified reference annotation (**sqantisim_modified.gtf**) and added the new columns to the index file.

### <a name="sim"></a>Step 3. Simulate reads

We start by choosing from which sequencing platform we want to simulate our long-reads. As we learned from a PacBio sample in the previous step, we are going to simulate PacBio reads. We will also simulate Illumina reads so our transcript identification pipeline can make use of this data to reconstruct the transcript models. As we want to simulate the same number of reads that we requested in the previous step, we want indicate it again this time.

```
python sqantisim.py sim \
    -i sqantisim_index.tsv \
    --gtf Homo_sapiens.GRCh38.chr12.gtf \
    --genome Homo_sapiens.GRCh38.dna.primary_assembly.chr12.fa \
    --pb --seed 1234
```

### <a name="recons"></a>Step 4. Run a transcriptome reconstruction pipeline

This step is independent from the SQANTISIM pipeline itself. You can continue the tutorial using the provided example dataset and skip this step.

In order to run our transcriptome reconstruction pipeline, we have to ensure that we are using the simulated reads as input and the **modified reference annotation** as reference, so the knowledge of the pipeline is biased. For this tutorial we are going to run the [FLAIR]() pipeline because it will serve as a good example as it uses a reference annotation and short read data to identify transcripts. In case you don't want to install and run FLAIR or any other transcript identification pipeline you can skip this step and follow the tutorial with the supplied example data set.

To install FLAIR refer to its [GitHub](https://github.com/BrooksLabUCSC/flair). As we are going to provide short read data, FLAIR needs a file with the splice-junction support. We will generate it using STAR.

```
# Indexing
STAR \
    --runMode genomeGenerate \
    --runThreadN 8 \
    --genomeDir $genome_dir \
    --genomeFastaFiles $genome_fasta

# Mapping
STAR \ 
    --runThreadN 8 \
    --genomeDir $genome_dir \
    --readFilesIn $r1 $r2 \
    --outFileNamePrefix $out \
    --alignSJoverhangMin 8  \
    --alignSJDBoverhangMin 1 \
    --outFilterType BySJout \
    --outSAMunmapped Within \
    --outFilterMultimapNmax 20 \
    --outFilterMismatchNoverLmax 0.04 \
    --outFilterMismatchNmax 999 \
    --alignIntronMin 20 \
    --alignIntronMax 1000000 \
    --alignMatesGapMax 1000000 \
    --sjdbScore 1 \
    --genomeLoad NoSharedMemory \
    --outSAMtype BAM SortedByCoordinate \
    --twopassMode Basic
```

 We will generate the long-read defined transcriptome with FLAIR in `123` mode using the `--check-splice` option and the other parameters as default.

```
python flair.py 123 \
    -r PacBio_simulated.fasta \
    -g Homo_sapiens.GRCh38.dna.primary_assembly.chr12.fa \
    -f sqantisim_modified.gtf \
    --shortread illumina_SJ.out.tab \
    -o longread_transcriptome \
    --tempdir temp_flair \
    --check_splice
```

### <a name="eval"></a>Step 5. Evaluate identification and discovery performance

Finally, we will generate the report with the evaluation metrics of the performance of the pipeline. As we used short read data to reconstruct our transcriptome, we can provide this data to SQANTISIM to generate some plots regarding how it was simulated and used. In order to use short read data, we must input a file of file names separated by space with the paths to the short read FASTQ files.

```
echo "fastq1 fastq2" > short_reads.fofn
```

Then we run SQANTIM in *eval* mode.

```
python sqantisim.py eval \
    --isoforms longread_transcriptome.gtf \
    --gtf sqantisim_modified.gtf \
    --genome Homo_sapiens.GRCh38.dna.primary_assembly.chr12.fa \
    -i sqantisim_index.tsv \
    --short_reads short_reads.fofn
    -d tutorial_eval \
    --min_support 3
```
