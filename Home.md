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

First, in terms of chromatin fragmentation, **open chromatin regions** is one of the reasons that can increase false positive rate. These regions easier allow shearing than closed chromatin regions and thus increase background noise. 

On the other hand, antibodies can also induce background noise because of cross-reactivity. 

Third, there may be variable sequencing efficiency of DNA regions with different base compositions.





Footnote: 
<a name="myfootnote1">1</a>: Footnote content goes here
<sup>[1](#myfootnote1)</sup>

***
