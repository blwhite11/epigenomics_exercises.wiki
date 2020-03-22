# Epigenomics Course: Final exercises 

### 1. Complete the Git exercise 1.

Link to the [Github repository](https://github.com/blwhite11/git_HandsOn)

### 2. Complete the Docker exercise 1. Make a Git repository containing the Dockerfile that you used to build your image and push it to GitHub. Add the URL that points to your image in DockerHub in the ‘description’ of the Dockerfile.

Link to the [GitHub repository](https://hub.docker.com/repository/docker/blwhite11/docker_handson)

### 3. Describe the workflow of a ChIP-seq experiment (experimental part)

The main goal of **Chromatin Immunoprecipitation (ChIP)** experiments is to identify genomic loci associated with specific **transcription factors (TFs)** and/or **histone modifications**. It uses antibody against the proteins of interest and, in the case of ChIP-sequencing (ChIP-seq), these antibodies can target the whole genome since it is combined with next generation sequencing.  

Any type of ChIP experiment comprises three basic steps: 

- The first goal is to tightly attach the proteins bound to DNA through covalent cross-links.  For doing that, cells are treated with formaldehyde or another chemical reagent. Isolated genomic DNA is sonicated to produce sheared, soluble chromatin. 

- In the second step, an antibody specific to the protein of interest (TFs or histones) is used to selectively coimmunoprecipitate the protein-bound DNA fragments that were covalently cross-linked. 

- Finally, the immunoprecipitated protein-DNA links are reversed to purify the DNA of interest. 

In the case of ChIP-sequencing,  oligonucleotide adapters are then added to the small stretches of DNA that were bound to the protein of interest to enable massively parallel sequencing. After size selection, all the resulting ChIP DNA fragments are sequenced simultaneously. 

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/59956254/77160502-b7906e00-6aa7-11ea-819c-1c45828e1620.PNG">
</p>


### 4. Why do we need a control in ChIP-seq experiments?

Some artifacts can arise during experimental steps and come to mistaken conclusions. 

* First, in terms of chromatin fragmentation, **open chromatin regions** is one of the reasons that can increase false positive rate. These regions easier allow shearing than closed chromatin regions and thus increase background noise. 

* On the other hand, antibodies can also induce background noise because of cross-reactivity. 

* Third, there may be variable sequencing efficiency of DNA regions with different base compositions.

Among the different types of controls, **nonspecific immunoglobulin G (IgG) antibodies** and **input chromatin** have been the most used ones. Additional controls for antibody specificity include targeted deletion or knockdown of the factor of interest by RNA-mediated interference. Many mice are available with knockout of transcription factors that have important regulatory functions in the immune system (such as GATA-3, STAT4, STAT5, STAT6 and so on); these would serve as ideal controls for testing antibody specificity. 

### 5. Explain at which stage of a ChIP-seq processing analysis and how we combine the information of ChIP and control reads. Describe the output files we get if we are using the tool MACS2.

In the **peak calling** stage of ChIP-seq analysis. The peak caller algorithm scans for enriched sites in the genome by comparing the fold-enrichment of the signal (amount of reads) in the ChIP sample and the control sample. Thus, in this step we use the **input DNA** to found statistically significant signals (high-quality peaks) in our problem samples. 

Model-based Analysis of ChIP-seq 2 (MACS2) algorithm captures the influence of genome complexity to evaluate the significance of enriched ChIP regions by modeling the reads distributions based on a local Poisson distribution.

First, MACS2 select 1000 high-quality peaks with ChIP reads enriched more than a thershold of fold-enrichment with respect to the input DNA (control). These regions are detected in a window of 2x*bandwith* (sonication size). Since in ChIP-seq experiments we sequence only the 5' end, we obtain two different distribution: plus/minus or Watson/Crick peaks. The defatult option of MACS2 to get the real distribution of peaks is to shift the reads of the two former peaks in the 5`-> 3' direction. Thus, all the tags are shifted d/2 towards the 3' end, where **d** is the distance between the summit peaks of the two distribution. 

Finally, MACS2 apply **Poisson distribution** to select reliable peaks. Poisson distribution is useful to model **events** that happens in intervals of time/distance/area, if these events occurs with a known average rate, lambda. This rate would be equal to the average of reads across the genome if the reads would scatter randomly in the genome. However, there are regions that have higher mean read count than others so MACS2 assummes lambda changes across the genome (dynamic Poisson distribution) to effectively capture local biases in the genome.

Tipically, a region is considered to have a significant tag enrichment if the p-value < 10e-5. However, each peak is considered an independent test and thus, we encounter a multiple testing problem which MACS2 resolves by estimating an empirical FDR for adjusting the p-values.

The output of MACS2 is narrowPeak file with **BED 6+4 format**. The first 6 columns of a standard BED file with 4 additional fields. The standard fields of any BED file are those relative to the position of the peak in the genome: chromosome name, start position and end position of peak, peak identifier, score for display in the USCS genome browser and strand (NA in the ChIP-seq experiment). MACS2 output BED files also include quantitative values associated to the peak summit: fold-change, log10pvalue, -log10qvalue and relative summit position to peak start. 

If the data is very large, output can be stored also in **bigBED format**. 

### 6. What is a pipeline? In the case of the ENCODE ChIP-seq pipeline, which steps of the analysis of ChIP-seq data does it contain?

Pipelines are a set of data processing elements connected in series, designed to streamline multiple complex analysis steps by linking the individual components into a single robust, efficient and reproducible workflow. 

Pipelines remove the repetitiveness of the analysis since a single command can run a multiple-step pipeline on thousand of samples, tipically required for the analysis of next-generation sequencing experiments. Thus, pipeline frameworks are useful tools in terms of job running efficiency, reproducibility and avoidance of human error usually associated with manual analysis. 

The [ENCODE ChIP-seq pipeline](https://www.encodeproject.org/data-standards/chip-seq/) starts **mapping** the reads contained in our input fastq files (output from the sequencing platform) to the genome index (fasta file constructed from the reference genome). 

The output of this step are the alignments ([bam file](https://www.encodeproject.org/help/file-formats/#bam)) for the control and ChIP-seq samples, to which **peak calling algorithm** and **signal generation** will be applied. As a result we obtain continuos values in bigWig files (fold-change over control and signal p-values) together with peaks information (BED files explained in 3.)

At this stage, different appoaches can be applied depending on the type of ChIP-seq experiment (replicated and unreplicated) and the targeted protein we are interested in (histone or transcription factors). However, all the approaches share the same goal: to obtain consistent enriched peaks. 

### 7. For the same EN-TEx donor that we have used in the hands-on session in class, use theExperiment Search Toolbar from the ENCODE portal to find all released experiments testing chromatin accessibility in stomach and sigmoid_colon (assembly GRCh38).

● Paste here the filters you have applied: 

    - EN-TEx donor: ENCDO451RUA
    - Assay type: DNA accessibility
    - Status: released
    - Genome assembly: GRCh38
    - Biosample term name: stomach AND sigmoid colon

● How many experiments are there?

There are [four experiments](https://www.encodeproject.org/search/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&status=submitted&status=in+progress&limit=all&assay_slims=DNA+accessibility&assembly=GRCh38&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach), two DNase-seq experiments and two ATAC-seq.

● Paste here the link to download the corresponding metadata file.

Here is the link: https://www.encodeproject.org/metadata/?type=Experiment&status=released&status=submitted&status=in+progress&assay_slims=DNA+accessibility&assembly=GRCh38&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach

### 8. Download the metadata retrieved in point 5. Parse it to get:

- File ID of bigWig file for fold-change over control in sigmoid_colon ATAC-seq experiment
- File ID of bigWig file for fold-change over control in stomach ATAC-seq experiment
- Paste the code used and the corresponding IDs.

Code to download the metadata:

```bash
../bin/download.metadata.sh "https://www.encodeproject.org/metadata/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&status=submitted&status=in+progress&assay_slims=DNA+accessibility&assembly=GRCh38&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach"
```

Code to get *bigWig* file in stomach ATAC-seq experiment: 

```bash
grep -F ATAC-seq metadata.tsv |\
grep -F stomach |\
awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget\tsample"}$2=="fastq"{print $1, $7, $19, "IP"}' > atac.stomach.ids.txt
```

Code to get *bigWig* file in sigmoid colon ATAC-seq experiment:

```bash
grep -F ATAC-seq metadata.tsv |\
grep -F sigmoid_colon |\
awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget\tsample"}$2=="fastq"{print $1, $7, $19, "IP"}' > atac.sigmoid.ids.txt
```

Code to see the corresponding IDs in stomach: 

```bash
cat atac.stomach.ids.txt
```
Output: 

| file_id | tissue | target | sample |
| ------------- | ------------- | ------------- | ------------- |
| ENCFF521ITF  | stomach  | - | IP  |
| ENCFF346CDZ  | stomach  | - | IP  |

Code to see the corresponding IDs in sigmoid colon: 

```bash
cat atac.sigmoid.ids.txt
```

Output:

| file_id | tissue | target | sample |
| ------------- | ------------- | ------------- | ------------- |
| ENCFF332SCG  | sigmoid_colon  | - | IP  |
| ENCFF591BAY  | sigmoid_colon  | - | IP  |

### 9. What is an aggregation plot?

An aggregation plot is a way of representing continuos ChIP-seq signal (pile-up, fold-change or p-value) over a set of genomic coordinates (provided in BED format). Thereby, these type of plots allow to inspect the results of a ChIP-seq experiment in regions of interest potentially associated with the histone mark or transcription factor we are studying. For example, we can use aggregation plots to inspect histone marks around transcription start sites (TSS). 

* Which tool do we use to generate one?

To aggregate the FC signal we used `aggregate` function from [bwtool](https://github.com/CRG-Barcelona/bwtool). As a result, we obtain information about the aggregated signal and their correspondant positions in the genome, so we can plot this information with `ggplots2`.

* Which input data do we need?

bigWig FC files and a Gencode annotation file. Moreover, we will need additional data depending on the aggregation plot we want to generate. For example, if we are interested in restricting the analysis only in the most and least expressed genes, we should supply gene expression information. 

* Have a look at the aggregation plot done during the hands-on

During the hands-on, we computed the aggregated FC signal of **H3K4me3** over a region +- 2 Kb from the first annotated TSS of each gene. We obtained the following plots: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77233529-57352580-6ba8-11ea-8548-8d30bcac3869.PNG">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77233538-65834180-6ba8-11ea-96bf-f868f1481b87.PNG">
</p>

- Are the plots consistent between the two tissues?

 Yes, they are consistent since they both share an enrichment in H3K4me3 around the TSS (narrow peak) in the most expressed genes, i.e. activated genes, whereas the peak is lower and broarder in the least expressed genes of both tissues.

- Is this what you would expect, given the relationship between H3K4me3 and gene expression?

Yes, since H3K4me3 is reported to be associated with *active transcription* and we find this mark is enriched around the TSS of the most expressed genes in both tissues. 

- Why is it important to know the approximate location of a specific histone mark with respect to the gene?

It's important in terms of efficiency because knowing the approaximate location of the histone mark we can restrict the signal research to these locations. 

On the other hand, ChIP-seq experiments mostly use monoclonal antibodies nowadays, which are specific for each histone mark and unlikely to cross-react with other histone marks. However, since every histone marks has its own canonical pattern of enrichment across the gene body, knowing the approximate location could be also useful in order to detect mistaken signals in our experiments. 

### 10. What type of plot are we using to visualize the correlation between two variables?

We are using scatter plots.

* Have a look at the plots generated during the hands-on to assess the correlation between expression and H3K4me3

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77234458-d75e8980-6bae-11ea-8c83-755ec6b820c2.PNG">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77234463-db8aa700-6bae-11ea-8de5-1212d1eef1a7.PNG">
</p>

- Are these results consistent between the two tissues?

Yes, as we can see in the plot we obtain similar Spearman's and Pearson's correlation coefficient in both tissues. 

- Would you expect this degree of correlation? Formulate an interpretation of the results.

I expected a higher degree of correlation, since we have studied that this histone marks is associated with active transcription. Nevertheless, we can observe a positive trend in both scatterplots, as we expected: higher FC signal is associated with higher levels of gene expression.  

However, we have to take into account that the correlation isn’t high because:

- The level of expression of a gene doesn’t depend only on histone marks since there is a lot of mechanims of regulation that can alter and control gene expression, e.g. transcription factors.  

- The dynamic range that we can measure for a histone marks isn’t comparable to expression. ChIP approach doesn't allow us to measure the total number of histone marks of the nucleosome, so in many cases we obtain a broader dynamic range of gene expression levels associated with the same value of histone marks.  

### 11. During the hands-on session, we have checked the level of expression of genes with tissue-specific H3K4me3 marking.

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77235402-96b63e80-6bb5-11ea-83e7-cb09121002a7.PNG">
</p>

* Are these results consistent with the degree of correlation we have observed in point 8?

Yes, they are, since in the first boxplot, when analysing all the genes (Genes marked by H3K4me3 in both tissues) we obtain higher median values of gene expression in both tissues. This is consistent with the positive trend observed in the correlation of H3K4me3 mark with higher gene expression levels. In conclusion, we have checked that genes with no marks in their promoters are very low expressed and viceversa.

* Do you observe any unexpected behavior?

In stomach specific marking we don't observe such a straightforward correlation of H3K4me3 mark in promoters and higher gene expression levels than this obtained in the sigmoid colon specific marking. Moreover, when analysing not marked gene promoters we clearly observe there is no gene expression in any of the tissues. However, it seems that there is some gene expression in stomach when analysing sigmoid colon specific marking. In any case, we should perform a statistical test to adress if the median of gene expression in stomach when analysing sigmoid colon specific marking together with stomach specific marking is different from 0 (as we obtain in not marked analysis). 

* How would you relate the presence of genes with tissue-specific marking with the GO terms obtained?

**Gene Enrichment sigmoid colon:**
<p>
  <img src="https://user-images.githubusercontent.com/59956254/77247313-31536380-6c30-11ea-9539-542923f69226.PNG">
</p>

For sigmoid colon we have only found six enrichment terms, three out of them related to neural growth and function. The first and most significant term is related to cell adhesion but, interestingly, homophilic interaction of family of cell adhesion molecules (L1) also plays pivotal role in regulating neurite outgrowth and [neural cell networking in vivo.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3406286/#B54)
On the other hand, L1 molecules are also enriched in some types of [colon cancers](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2171754/).
Finally, although GO enrichment terms related to neural growth could amaze us in the first instance, we have to take into account that **enteric nervous system** is considered as a [second brain](https://www.tandfonline.com/doi/abs/10.3810/hp.1999.07.153?journalCode=ihop20) in our bodies, due to the high density of neurons that govern the gastrointestinal tract. 


**Gene Enrichment stomach:**
<p>
  <img src="https://user-images.githubusercontent.com/59956254/77247316-31ebfa00-6c30-11ea-9467-5695d16ab51e.PNG">
</p>

[Click](http://metascape.org/gp/Content/CyJS/index.html?session_id=tui0lxzj0&Network=GONetwork&Style=ColorByCluster#/) to explore GO network in stomach. 

In stomach, GO terms are mostly related to innate and adaptative immune system. In this case, stomach immune system have been widely studied in [*Helicobacter pylori* infection](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3925852/), the most common bacterial infection worldwide since it can persist in the gastric mucosa leading to inflammatory processes.  

### 12. Have a look at the Venn diagram generated in the last task.

<p align="center>
  <img src="https://user-images.githubusercontent.com/59956254/77248256-52b84d80-6c38-11ea-88b1-00d8da29348f.png">
</p>

* Comment on the number of peaks shared: is there more sharing between peaks of different type in the same tissue (e.g. H3K4me3 & POLR2A of stomach), or between peaks of the same type in different tissues (e.g. H3K4me3 of stomach and sigmoid
colon)?

There is more sharing between peaks of the same type in different tissues. For instance, stomach and sigmoid colon H3K4me3 share 5359 peaks, whereas stomach H3K4me3 and stomach POLR2A only share 36 peaks. However, when we look at POLR2A peaks instersect, stomach and sigmoid colon only share 4 peaks but they share more peaks with H3K4me3. 

As a conclussion we could say that when we find the POLR2A signal is likely to encounter also the mark from H3K4me3. Conversely, finding the H3K4me3 doesn't imply to correlate with a POLR2A signal. 

### 13. (Extra question) Compute the percentage of genes with peaks of H3K4me3 and H3K27ac in the same donor and tissues we have used during the hands-on

* Provide the code:

1. Download peak calling and FC signal files 

```bash
grep -F H3K27ac metadata.tsv |\
awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget" } $2=="bigBed_narrowPeak" && $3=="stable_peaks" && $44!="hg19" {print $1, $7, $19}' > bigBed.H3K27ac.peaks.ids.txt
```
```bash
cut -f1 bigBed.H3K27ac.peaks.ids.txt |\
tail -n+2 |\
while read filename; do
  wget -P bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done
```

```bash
grep -F H3K27ac metadata.tsv |\
awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget" } $2=="bigWig" && $3=="fold_change_over_control" && $44!="hg19" {print $1, $7, $19}' > bigWig.H3K27ac.FC.ids.txt
```
```bash
cut -f1 bigWig.H3K27ac.FC.ids.txt |\
tail -n+2 |\
while read filename; do
  wget -P bigWig.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigWig"
done
```

- Check the integrity of the downloaded files 

```bash
for file_type in bigBed bigWig; do

  # retrieve original MD5 hash from the metadata
  ../bin/selectRows.sh <(cut -f1 "$file_type".*.ids.txt) metadata.tsv | cut -f1,41 > "$file_type".files/md5sum.txt

  # compute MD5 hash on the downloaded files 
  cat "$file_type".files/md5sum.txt |\
  while read filename original_md5sum; do 
    md5sum "$file_type".files/"$filename"."$file_type" |\
    awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}' 
  done > tmp 
  mv tmp "$file_type".files/md5sum.txt

  # make sure there are no files for which original and computed MD5 hashes differ
  awk '$2!=$3' "$file_type".files/md5sum.txt

done
```

2. Convert bigBed files of H3K27ac peaks to BED files with the bigBedToBed command:

- Genes with peaks of H3K27ac in each tissue 

```bash
tail -n+2 bigBed.H3K27ac.peaks.ids.txt |\
cut -f1 |\
while read filename; do
  bigBedToBed bigBed.files/"$filename".bigBed bed.files/"$filename".bed
done
```

```bash
cut -f-2 bigBed.H3K27ac.peaks.ids.txt |\
tail -n+2 |\
while read filename tissue; do 
  bedtools intersect -a bed.files/gencode.v24.protein.coding.non.redundant.TSS.bed -b bed.files/"$filename".bed -u |\
  cut -f7 |\
  sort -u > downstream.analyses/peaks.analysis/genes.with.peaks."$tissue".H3K27ac.txt
done
```

- Genes marked by H3K27ac in both tissues:

```bash
../bin/selectRows.sh downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K27ac.txt downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K27ac.txt |\
cut -d "." -f1 > downstream.analyses/peaks.analysis/genes.marked.both.tissues.H3K27ac.txt
```

- Genes with tissue-specific marking:

Sigmoid colon-specific marking: 

```bash
../bin/discardRows.sh downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K27ac.txt downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K27ac.txt |\
cut -d "." -f1 > downstream.analyses/peaks.analysis/genes.with.sigmoid_colon.specific.peaks.H3K27ac.txt
```

```bash
../bin/discardRows.sh downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K27ac.txt downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K27ac.txt |\
cut -d "." -f1 > downstream.analyses/peaks.analysis/genes.with.stomach.specific.peaks.H3K27ac.txt
```

- Genes not marked in any of the two tissues:

```bash
../bin/discardRows.sh <(cat downstream.analyses/peaks.analysis/genes.marked.both.tissues.H3K27ac.txt downstream.analyses/peaks.analysis/genes.with.stomach.specific.peaks.H3K27ac.txt downstream.analyses/peaks.analysis/genes.with.sigmoid_colon.specific.peaks.H3K27ac.txt) <(cut -f7 bed.files/gencode.v24.protein.coding.gene.body.bed |\
cut -d "." -f1) > downstream.analyses/peaks.analysis/genes.not.marked.H3K27ac.txt
```

3. Compute Venn Diagram

```bash
Rscript ../bin/VennDiagram.4groups.R --setA downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K4me3.txt --setB downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K27ac.txt --setC downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K4me3.txt --setD downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K27ac.txt --output downstream.analyses/peaks.analysis/Venn.Diagram.H3K4me3.H3K27ac.pdf
```
* Provide the Venn Diagram of the intersection

![vennH3k4me3 h3k27ac](https://user-images.githubusercontent.com/59956254/77250346-b5fdac00-6c47-11ea-9f68-ca6aab4bdb89.png)

### References

[Halling-Brown M., Shepherd A.J. (2008) Constructing Computational Pipelines. In: Keith J.M. (eds) Bioinformatics. Methods in Molecular Biology™, vol 453. Humana Press](https://www.ncbi.nlm.nih.gov/pubmed/18712319)

Kidder, B. L., Hu, G., & Zhao, K. (2011). ChIP-Seq: Technical considerations for obtaining high-quality data. Nature Immunology, 12(10), 918–922. https://doi.org/10.1038/ni.2117

Mardis, E. R. (2007). ChIP-seq : welcome to the new frontier Prion biology : the quest for the test. Nature Methods, 4(8), 613–614. Retrieved from http://www.ncbi.nlm.nih.gov/pubmed/17664943
***
