# Detection of Translation Products from Alternative Open Reading Frames
## Drew Vander Wood, Riddhiman K Garge

As DNA sequencing platforms are increasingly becoming faster, massively parallelized, and financially affordable, genetic blueprints of many organisms are being rapidly decoded. However, their implications to health, disease, and variation remains poorly understood. The proteome is a direct translation of these genetic blueprints executing a vast majority of cellular tasks contained within genomes. There remains many facets yet to be understood about the regulation and dynamics of the proteomes. Mature mRNAs transcribed from the genome possess an open reading frame which ultimately translates into a certain protein. Cellular mechanisms have evolved to increase proteome complexity by encoding more than a single protein per gene or translating more than one protein per transcript. A recent report used mass spectrometry based approaches to experimentally detected a number of alternate proteins (insert ref) in the human proteome suggesting an as of yet unexplored level of proteomes complexity. 
We will extend this to already existing mass spectrometry based proteomics and/or expression data to identify the fraction of the proteome translating alternative ORFs in various human cell types. Further this pipeline can be extended to different model organisms (including Saccharomyces cerevisiae, Drosophila melanogaster, and Mus musculus ). We propose using a variety of bioinformatics techniques including statistical search tools like SearchGUI and PeptideShaker to mine available proteome data to discover alternative proteins resulting from translation of alternative ORFs.


## **Defining Alternative ORFs**

![AltORF Figure](https://github.com/dvanderwood/AltProteome/blob/master/images/Altorfs_1.png?raw=true)

We have chosen to define altORFs as sequences with a start codon in the UTRs and overlapping with reference ORFs inclusive of all reading frames greater than 40 codons. We curated ~125,000 possible protein sequences for our lookup database generated from _in silico_ translation from Vanderperre _et.al_ (1).