# Results

![Results figure](https://github.com/dvanderwood/AltProteome/blob/master/images/Alt_orfs_results.png?raw=true)

After running our SearchGUI and PeptideShaker pipeline on the HEK and HeLa fractionation datasets, we were independently able to identify ~2900 and ~1900 proteins respectively. The figure above also describes the distribution of Peptide and PSM counts across the two datasets. As shown in the figure below, we found evidence for only 13 confidently identified AltORFs from a starting database of ~130,000 sequences.

![Stats figure](https://github.com/dvanderwood/AltProteome/blob/master/images/Stats_alt_orfs.png?raw=true)


From our analysis we found only 2 unique peptides mapping confidently to 2 AltORFs. After searching the UniProt database, we find that the AltORF(s) shares ~90% sequence identity to [human alpha-enolase isoform 1](http://www.uniprot.org/uniprot/P06733) co-eluting in all fractions where the AltORF was observed. Even though these peptides were unique to the AltORFs we found that they differed from alpha-enolase by 3 amino acids. We speculate that these mutations are natural variants tolerated by the protein presently undocumented in the Uniprot database. However, further validation will be required to determine whether these peptides truly came from an alternatively translated reading frame.

# Future Directions

As Vanderperre _et.al_ have shown the presence of AltORFs _in vivo_ further validation with multiple fractionation experiments would be required to confidently identify alternatively translated reading frames. Reducing the search space by filtering out known proteins or validating poorly identified proteins with confident spectra may help with the search algorithms performing better in detecting (presumably) AltORFs that are translated at a lower level. Our pipeline can be extended to other proteomics datasets to understand differences in the alternative proteome if existent. 






