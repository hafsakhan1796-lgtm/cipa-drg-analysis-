# cipa-drg-analysis

# Congenital Insensitivity to Pain with Anhidrosis (CIPA): Why People With Pain Insensitivity Can't Feel Pain 

A small project using Python to analyze five pain-insensitivity genes in human dorsal root ganglion neurons, with a figure comparing two ways pain signaling can fail. 

## Question 

Why can't people with CIPA feel pain, and how is that different from painlessness caused by a loss of function mutation in SCN9A? 

## Background 

Normally, when NGF binds to TrkA which is located on the membrane of developing nociceptors, TrkA dimerizes and autophosphorylates, activating several downstream survival pathways, including MAPK (RAS/RAF) and PI3K/AKT. The activation of these pathways leads to the survival and development of sensory neurons. 

CIPA is an autosomal recessive genetic disorder, caused by a loss of function mutation in the NTRK1 gene. NTRK1 (Neurotrophic receptor tyrosine kinase 1) encodes for TrkA. The mutation in the NTRK1 gene leads to impaired and nonfunctional TrkA. NGF is still produced, however it cannot cannot signal through TrkA, therefore no activation of the kinase domain, no autophosphorylation and no activation of several downstream survival pathways. Without the activation of the survival pathways, the neuron dies by apoptosis during development. 

In contrast, SCN9A is a gene that encodes for Nav1.7. Nav1.7 is a voltage-gated sodium channel protein found in nerve cells, mainly in nociceptors, that helps set neuronal excitability. In congenital insensitivity to pain (CIP) caused by SCN9A, a loss of function mutation leads to a non-functional Navi.17. The neurons are present, but they are unable to generate an action potential in the first place.

## Data 

I used the single-nucleus RNA-seq dataset from Nguyen et al. (2021), "Single-nucleus transcriptomic analysis of human dorsal root ganglion neurons" (*eLife*), available in GEO under accession GSE168243. It contains 1,837 neuronal nuclei from human lumbar (L4 and L5) dorsal root ganglia, collected from transplant donors. A nucleus is the compartment of a cell that holds its DNA, and in this kind of experiment each nucleus is isolated and its RNA is sequenced to show which genes that cell is using. The DRG (dorsal root ganglion) is a cluster of sensory neuron cell bodies just outside the spinal cord, and it includes the pain-sensing neurons (nociceptors).

## Methods 
I used Python in Google Colab, using pandas and matplotlib 
First I built a table of 5 gene (NTRK1, NGF, SCN9A, PRDM12, SCN11A) with columns for the protein, its role, the type of failure (development or signaling, my classification based on the literature), and the inheritance pattern. The inheritance column comes from the gene table in Drissi et al. (2020), and the mechanism comes from that paper and Indo (2012).

Second,  I downloaded the dataset archive from GEO (GSE168243), unpacked it, and loaded the 6 sample files (one per preparation) into pandas.

Third, I merged the files into one table with 58,188 genes and 1,837 nuclei. To check the merge, I confirmed that the nuclei count matched the sum of the six files (212 + 152 + 770 + 281 + 80 + 342) and that the table had no missing values.

Fourth, For each gene in my panel, I calculated the percentage of nuclei where the gene was detected, meaning at least one RNA read was counted. I divided the number of nuclei with a count above zero by the total of 1,837 and multiplied by 100.

Lastly, I made 4 figures: the number of genes by failure type, the number of genes by inheritance pattern, the percentage of neurons with each gene detected (colored by failure type), and a diagram comparing the normal NGF-TrkA pathway with CIPA and with SCN9A loss of function.

## Code

The full analysis is in the notebook [cipa_project.ipynb](cipa_project.ipynb). The core steps are below.

```python
# this cell is going to merge the six sample files into one table and calculate the percentage of nuclei where each gene was detected
import glob
import pandas as pd

# load the six sample files and merge them side by side (genes = rows, nuclei = columns)
files = sorted(glob.glob("GSM*.csv.gz"))
tables = [pd.read_csv(f, index_col=0) for f in files]
all_cells = pd.concat(tables, axis=1)

# the five genes in the panel
gene_list = ["NTRK1", "NGF", "SCN9A", "PRDM12", "SCN11A"]

# percentage of nuclei where each gene has a count above zero
pct_all = (all_cells.loc[gene_list] > 0).sum(axis=1) / all_cells.shape[1] * 100
print(pct_all.round(1))
```

## Results 

Across 1,837 human DRG neurons, SCN9A was detected in the most nuclei (70.0%), followed by SCN11A (56.6%), NTRK1 (33.5%), PRDM12 (24.6%), and NGF least often (3.2%). The two sodium channel genes, which fall under the "signaling" failure type, were the most widely detected. NGF being so rare fits the biology: NGF is a signal that neurons receive, and it is made mainly by the tissues they connect to, not by the neurons themselves. NTRK1, which encodes the NGF receptor TrkA, was detected in about a third of neurons, which fits the idea that only some sensory neurons depend on NGF.

![Figure 1: Number of genes in the panel by type of failure](fig1_failure_type.png)

![Figure 2: Number of genes in the panel by inheritance pattern](fig2_inheritance.png)

![Figure 3: Percentage of human DRG neurons (n = 1,837) with each gene detected, colored by failure type](fig3_expression.png)

![Figure 4: Mechanism diagram comparing the normal NGF-TrkA pathway, CIPA, and SCN9A loss of function](fig4_mechanism.png)

## Limitations 

I used data that had only neurons and the files I used had no cell-type labels. I can't say which neuron classes (for example, nociceptors) express each gene, or whether NTRK1 and SCN9A are found in the same cells. My gene panel is only small, only five genes, and the development vs. signaling classification is mine, based on the literature. The data are from adult neurons, so how often a development gene is detected here says nothing about how important it was earlier in life.

## What I learned 

One of the most important thing I learned is that CIPA and SCN9A related painlessness fail in opposite ways. In CIPA the pain-sensing neurons die during development, while in SCN9A the neurons are present but they cannot fire signals. 
I predicted that NGF would be widely detected was wrong, which lead to learn where NGF is made. 

## Acknowledgement

I wrote the code step by step with the help from an AI assistant (Claude), and ran, debugged all of it myself.

## References
1. Nguyen MQ, von Buchholtz LJ, Reker AN, Ryba NJP, Davidson S. Single-nucleus transcriptomic analysis of human dorsal root ganglion neurons. *eLife*. 2021;10:e71752. https://doi.org/10.7554/eLife.71752
2. Drissi I, Woods WA, Woods CG. Understanding the genetic basis of congenital insensitivity to pain. *British Medical Bulletin*. 2020;133:65-78. https://doi.org/10.1093/bmb/ldaa003
3. Indo Y. Nerve growth factor and the physiology of pain: lessons from congenital insensitivity to pain with anhidrosis. *Clinical Genetics*. 2012;82:341-350.

**Dataset:** Nguyen et al. (2021). Gene Expression Omnibus accession GSE168243. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168243 


