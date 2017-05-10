# Pipeline Overview

![Workflow figure](https://github.com/dvanderwood/AltProteome/blob/master/images/Workflow.png?raw=true)

## Generation of Search Database

We used the UniProt _Homo sapiens_ proteome and concatenated the _in silico_ generated altORFs to generate a single search [database file](https://github.com/dvanderwood/AltProteome/blob/master/searchgui_and_peptideshaker_info/Human_UniProt_Ref_Accession_with_altorfs_concatenated_target_decoy.fasta). Further using [SearchGUI](http://compomics.github.io/projects/searchgui.html), a statistical tool that integrates results from multiple database search algorithms for protein identification. Results were processed using [PeptideShaker](http://compomics.github.io/projects/searchgui.html).

## Search Parameters

We used the default SearchGUI parameters for Spectrum Matching, Spectrum Annotation, Sequence Matching, PTM localization, PSM scoring, Fraction Analysis, Protein Inference and Import filters. We filtered the peptide lengths between 8-30 amino acids allowing a Precursor Deviation of 10 ppm. For Validation levels we allowed a 1% FDR at the PSM, peptide and protein levels. We used the following peptide search engines: OMSSA, MS-GF+, X! Tandem.

The search settings can be examined in detail in [Hs_mock_test_ref+altorfs.par](https://github.com/dvanderwood/AltProteome/blob/master/searchgui_and_peptideshaker_info/Hs_mock_test_ref%2Baltorfs.par).

## Dataset 

For our anaylses we used the Wan _et.al_ (2) human fractionation datasets. [ProteomeXchange dataset link](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD002322)
We specifically focused on 2 human (HEK and HeLa cell lines) fraction datasets for our project.

## Work Flow Automation

Automation of the SearchGui and PeptideShaker processes was done using [search_shaker_auto_server.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/search_shaker_auto_server.py) and a simple bash loop over each individual fractionation file.


## Post Pipeline Processing

After the reports for each fraction were processed by Peptide Shaker, scripts were prepared to parse through and pull out the relevant data. These scripts are located in the [python scripts](https://github.com/dvanderwood/AltProteome/tree/master/python_scripts) folder.

### Post Processing Steps
* Determine the number of total confident proteins identified across all fractions via [protein_report_parser_confidents.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser_confidents.py). Equivalent scripts for peptide and psi counts are located in the scripts folder.
* Parse out all altORFs identified, confident or doubtful, for each fraction via [protein_report_parser.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser.py).
* Combine all confident and doubtful identified altORFs from all the fractions into two files, one for the confident and one for doubtful proteins, via [protein_parsed_combiner.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_parsed_combiner.py).
* Check for unique confident, altORFs via [combined_protein_parsed_unique_checker.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/combined_protein_parsed_unique_checker.py).
* Check for overlaps between the altORFs identified in each data set via [overlap.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/overlap.py).
* Find all the peptides related to the unique, confident altORFS via [peptide_report_parser_by_protein.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/peptide_report_parser_by_protein.py).
* Check confident altORFs identified versus Vanderperre et.al's AltORF results via [comparisons.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/comparisons.py).