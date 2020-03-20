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

### 2. Why do we need a control in ChIP-seq experiments?

Some artifacts can arise during experimental steps and come to mistaken conclusions. 

* First, in terms of chromatin fragmentation, **open chromatin regions** is one of the reasons that can increase false positive rate. These regions easier allow shearing than closed chromatin regions and thus increase background noise. 

* On the other hand, antibodies can also induce background noise because of cross-reactivity. 

* Third, there may be variable sequencing efficiency of DNA regions with different base compositions.

Among the different types of controls, **nonspecific immunoglobulin G (IgG) antibodies** and **input chromatin** have been the most used. However, IgG may be less desirable in certain circumstances because of the following reasons: most IgG antibodies are not obtained from true preimmune serum from the same animal in which the specific antibody was raised; and IgG antibodies usually immunoprecipitate much less DNA than specific antibodies do, and thus limited genomic regions from the control may be overamplified during the library construction step. In this case, the resulting sequence ‘reads’ will not cover the genome as sufficiently as a background model would for peak identification. Therefore, input chromatin serves as a better control for bias in chromatin fragmentation and variations in sequencing efficiency; additionally, it provides greater and more evenly distributed coverage of the genome. However, normal IgG antibodies and input chromatin are not the appropriate controls for addressing the cross-reactivity of antibodies, which can be controlled for through
the use of true preimmune serum or a different antibody that is specific for the same factor but recognizes a different epitope. Additional controls for antibody specificity include targeted deletion or knockdown of the factor of interest
by RNA-mediated interference. Many mice are available with knockout of transcription factors that have important regulatory functions in the immune system (such as GATA-3, STAT4, STAT5, STAT6 and so on); these would serve as ideal controls for testing antibody specificity.
In these cases, because expression of the protein should be diminished to background amounts, any potential DNA-binding events can be assumed to be nonspecific.




Footnote: 
<a name="myfootnote1">1</a>: Footnote content goes here
<sup>[1](#myfootnote1)</sup>

***
