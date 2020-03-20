# Final exercises Epigenomics Course

### 1. Describe the workflow of a ChIP-seq experiment (experimental part)

The main goal of **Chromatin Immunoprecipitation (ChIP)** experiments is to identify genomic loci associated with specific **transcription factors (TFs)** and/or **histone modifications**. It uses antibody against the proteins of interest and, in the case of ChIP-sequencing (ChIP-seq), these antibodies can target the whole genome since it is combined with next generation sequencing.  

Any type of ChIP experiment comprises three basic steps: 

- The first goal is to tightly attach the proteins bound to DNA through covalent cross-links.  For doing that, cells are treated with formaldehyde or another chemical reagent. Isolated genomic DNA is sonicated to produce sheared, soluble chromatin. 

- In the second step, an antibody specific to the protein of interest (TFs or histones) is used to selectively coimmunoprecipitate the protein-bound DNA fragments that were covalently cross-linked. 

- Finally, the immunoprecipitated protein-DNA links are reversed to purify the DNA of interest. 

In the case of ChIP-sequencing,  oligonucleotide adapters are then added to the small stretches of DNA that were bound to the protein of interest to enable massively parallel sequencing. After size selection, all the resulting ChIP DNA fragments are sequenced simultaneously. 

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/59956254/77160502-b7906e00-6aa7-11ea-819c-1c45828e1620.PNG">
</p>
(REFERENCIA) 

### 2. Why do we need a control in ChIP-seq experiments?

Some artifacts can arise during experimental steps and come to mistaken conclusions. 

* First, in terms of chromatin fragmentation, **open chromatin regions** is one of the reasons that can increase false positive rate. These regions easier allow shearing than closed chromatin regions and thus increase background noise. 

* On the other hand, antibodies can also induce background noise because of cross-reactivity. 

* Third, there may be variable sequencing efficiency of DNA regions with different base compositions.

Among the different types of controls, **nonspecific immunoglobulin G (IgG) antibodies** and **input chromatin** have been the most used ones. Additional controls for antibody specificity include targeted deletion or knockdown of the factor of interest by RNA-mediated interference. Many mice are available with knockout of transcription factors that have important regulatory functions in the immune system (such as GATA-3, STAT4, STAT5, STAT6 and so on); these would serve as ideal controls for testing antibody specificity. (REFERENCIA)

### 3. Explain at which stage of a ChIP-seq processing analysis and how we combine the information of ChIP and control reads. Describe the output files we get if we are using the tool MACS2.

In the **peak calling** stage of ChIP-seq analysis. Once we obtain a combined profile from the two strands (in the case of single-ended experiments), the peak caller algorithm scan for enriched sites in the genome by comparing the fold-enrichment of the signal (amount of reads) in the ChIP sample and the control sample. Thus, in this step we use the **input DNA** to "adjust" the found statistically significant signals in our problem samples. 

Model-based Analysis of ChIP-seq 2 (MACS2) algorithm captures the influence of genome complexity to evaluate the significance of enriched ChIP regions by modeling the read distributions based on a local Poisson distribution. Tipically, a region is considered to have a significant tag enrichment if the p-value < 10e-5. However, each peak is considered an independent test and thus, when we encounter a multiple testing problem, so MACS2 estimates an empirical FDR for adjusting the p-values.

The output of MACS2 is a BED files containing valuable information of the detected peaks. The required fields of any BED file are those relative to the position of the peak in the genome: chromosome name, start position and end position of peak. In the case of MACS2, output BED files also include: peak identifier, integer score for display in the USCS genome browser, NA (because of the lack of strand info for ChIP-seq), fold-change at peak summit,-log10pvalue at peak summit, -log10qvalue at peak summit and relative summit position to peak start. 


Footnote: 
<a name="myfootnote1">1</a>: Footnote content goes here
<sup>[1](#myfootnote1)</sup>

***
