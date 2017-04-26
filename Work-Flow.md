# Pipeline Overview

![Workflow figure](https://github.com/dvanderwood/AltProteome/blob/master/images/altorfs_2.png?raw=true)


Automation of the SearchGui and Peptide Shaker processes was done using [search_shaker_auto_server.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/search_shaker_auto_server.py) and a simple bash loop over each individual fractionation file.


## Post Pipeline Processing

After the reports for each fraction were processed by Peptide Shaker scripts were prepared to parse through and pull out the relevant data. The aforementioned scripts are located in the [python scripts](https://github.com/dvanderwood/AltProteome/tree/master/python_scripts) folder.

### Post Processing Steps
* Determine the number of total confident proteins identified across all fractions via [protein_report_parser_confidents.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser_confidents.py)
* Parse out all alternative ORFs identified, confident or doubtful, for each fraction via [protein_report_parser.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_report_parser.py)
* Combine all confident and doubtful identified alternative ORFs from all the fractions into two files, one for the confident and one for doubtful proteins, via [protein_parsed_combiner.py](https://github.com/dvanderwood/AltProteome/blob/master/python_scripts/protein_parsed_combiner.py)