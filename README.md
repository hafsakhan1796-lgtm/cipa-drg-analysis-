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
First I built a table of 5 gene (NTRK1, NGF, SCN9A, PRDM12, SCN11A)


