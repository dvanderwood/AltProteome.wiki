# Pipeline Overview

![Workflow figure](https://github.com/dvanderwood/AltProteome/blob/master/images/altorfs_2.png?raw=true)

## Generation of Search Database

We used the UniProt _Homo sapiens_ proteomes and concatenated the _in silico_ generated altORFs to generate a single search database file. Further using SearchGUI, a statistical tool that integrates searches from multiple database search engines for protein identification. 

## Search Parameters

We used the default SearchGUI parameters for spectrum Matching, Spectrum Annotation, PTM localization, PSM scoring etc. We filtered the peptide lengths between 8-10 amino acids allowing a Precursor Deviation of 10 ppm. For Validation levels we allowed a 1% FDR at the PSM, peptide and protein levels. We used the following search algorithms: OSMSA, MS-GF+, X! Tandem.

The search settings can be examined in detail in [Hs_mock_test_ref+altorfs.par](https://github.com/dvanderwood/AltProteome/blob/master/searchgui_and_peptideshaker_info/Hs_mock_test_ref%2Baltorfs.par).


## Automation

Automation of the SearchGui and Peptide Shaker processes was done using [search_shaker_auto_server.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/search_shaker_auto_server.py) and a simple bash loop over each individual fractionation file.


## Post Pipeline Processing

After the reports for each fraction were processed by Peptide Shaker scripts were prepared to parse through and pull out the relevant data. The aforementioned scripts are located in the [python scripts](https://github.com/dvanderwood/AltProteome/tree/master/python_scripts) folder.

### Post Processing Steps
* Determine the number of total confident proteins identified across all fractions via [protein_report_parser_confidents.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser_confidents.py).
* Parse out all alternative ORFs identified, confident or doubtful, for each fraction via [protein_report_parser.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser.py).
* Combine all confident and doubtful identified alternative ORFs from all the fractions into two files, one for the confident and one for doubtful proteins, via [protein_parsed_combiner.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_parsed_combiner.py).